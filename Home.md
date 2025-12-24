import os
import math
import logging
from datetime import datetime, timedelta
from typing import List, Optional, Dict, Literal

from fastapi import (
    FastAPI, UploadFile, File, Depends, BackgroundTasks, HTTPException, Body
)
from fastapi.middleware.cors import CORSMiddleware
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm
from jose import JWTError, jwt
from passlib.context import CryptContext
from sqlalchemy import (
    create_engine, Column, Integer, String, Float, Boolean,
    DateTime, ForeignKey, Index
)
from sqlalchemy.orm import sessionmaker, Session, declarative_base, relationship
from pydantic import BaseModel, Field, field_validator

import stripe

# -----------------------------------------------------------------------------
# Configuration
# -----------------------------------------------------------------------------
APP_TITLE = "TurnAI Clean - Production Backend"
APP_DESC = "AI-enhanced marketplace for short-term rental turnover cleaning"
APP_VERSION = "1.2.0"

SECRET_KEY = os.getenv("JWT_SECRET", "dev_secret_change_me")
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = int(os.getenv("ACCESS_TOKEN_EXPIRE_MINUTES", "60"))

stripe.api_key = os.getenv("STRIPE_SECRET_KEY", "")

DATABASE_URL = os.getenv("DATABASE_URL", "sqlite:///./turnai_full_utils.db")
ENGINE_KWARGS = (
    {"connect_args": {"check_same_thread": False}}
    if DATABASE_URL.startswith("sqlite")
    else {}
)

engine = create_engine(DATABASE_URL, echo=False, **ENGINE_KWARGS)
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)
Base = declarative_base()

# -----------------------------------------------------------------------------
# Logging
# -----------------------------------------------------------------------------
logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s [%(name)s] %(message)s",
)
logger = logging.getLogger("turnai")

# -----------------------------------------------------------------------------
# Auth setup
# -----------------------------------------------------------------------------
pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")

def verify_password(plain: str, hashed: str) -> bool:
    return pwd_context.verify(plain, hashed)

def hash_password(password: str) -> str:
    return pwd_context.hash(password)

def create_access_token(data: dict, expires_delta: Optional[timedelta] = None) -> str:
    to_encode = data.copy()
    expire = datetime.utcnow() + (expires_delta or timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES))
    to_encode.update({"exp": expire})
    return jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)

def get_current_identity(token: str = Depends(oauth2_scheme)) -> Dict[str, str]:
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        sub = payload.get("sub")
        role = payload.get("role")
        if not sub or not role:
            raise HTTPException(status_code=401, detail="Invalid token payload")
        return {"sub": sub, "role": role}
    except JWTError:
        raise HTTPException(status_code=401, detail="Invalid token")

# -----------------------------------------------------------------------------
# SQLAlchemy models
# -----------------------------------------------------------------------------
class Cleaner(Base):
    __tablename__ = "cleaners"

    id = Column(Integer, primary_key=True, index=True)
    name = Column(String(100), nullable=False, index=True, unique=True)
    lat = Column(Float, nullable=False)
    lon = Column(Float, nullable=False)
    rating = Column(Float, default=4.8, nullable=False)
    available = Column(Boolean, default=True, nullable=False)
    stripe_account_id = Column(String(100), unique=True, nullable=True)
    fcm_token = Column(String(255), nullable=True)
    password_hash = Column(String(255), nullable=False)

    assigned_jobs = relationship("Job", back_populates="assigned_cleaner")

    __table_args__ = (
        Index("ix_cleaners_location", "lat", "lon"),
        Index("ix_cleaners_available", "available"),
    )


class Job(Base):
    __tablename__ = "jobs"

    id = Column(Integer, primary_key=True, index=True)
    host_id = Column(String(100), nullable=False, index=True)
    description = Column(String(500), nullable=False)
    lat = Column(Float, nullable=False)
    lon = Column(Float, nullable=False)
    estimated_price = Column(Float, nullable=False)
    status = Column(String(20), default="pending", nullable=False, index=True)
    assigned_cleaner_id = Column(Integer, ForeignKey("cleaners.id"), nullable=True)
    payment_intent_id = Column(String(100), unique=True, nullable=True)
    created_at = Column(DateTime, default=datetime.utcnow, nullable=False, index=True)

    assigned_cleaner = relationship("Cleaner", back_populates="assigned_jobs")

    __table_args__ = (
        Index("ix_jobs_location", "lat", "lon"),
        Index("ix_jobs_status", "status"),
        Index("ix_jobs_created", "created_at"),
    )


Base.metadata.create_all(bind=engine)

# -----------------------------------------------------------------------------
# Pydantic schemas
# -----------------------------------------------------------------------------
class Role(str):
    pass  # used for clarity

UserRole = Literal["host", "cleaner"]

class CleanerCreate(BaseModel):
    name: str = Field(..., min_length=1, max_length=100)
    lat: float
    lon: float
    password: str = Field(..., min_length=8)
    stripe_account_id: Optional[str] = None
    fcm_token: Optional[str] = None

    @field_validator("lat")
    @classmethod
    def validate_latitude(cls, v: float) -> float:
        if not (-90 <= v <= 90):
            raise ValueError("Latitude must be between
