# Backend Development Guide - Rishab
## Smart Healthcare Assistant Backend

---

As the backend developer, you will:
1. Design and implement RESTful APIs using FastAPI
2. Implement the decision tree logic for symptom evaluation
3. Create business logic for medicine suggestions
4. Ensure API security and validation
5. Write comprehensive tests
6. Document API endpoints
7. Optimize performance and scalability

---

## Backend Project Structure

```
backend/
├── app/
│   ├── __init__.py
│   ├── main.py                 # FastAPI application entry point
│   │
│   ├── api/
│   │   ├── __init__.py
│   │   ├── dependencies.py     # Dependency injection
│   │   └── endpoints/
│   │       ├── __init__.py
│   │       ├── symptoms.py     # Symptom-related endpoints
│   │       ├── medicines.py    # Medicine-related endpoints
│   │       └── suggestions.py  # Suggestion engine endpoints
│   │
│   ├── core/
│   │   ├── __init__.py
│   │   ├── config.py          # Configuration management
│   │   ├── security.py        # Security utilities
│   │   └── decision_engine.py # Core decision tree logic
│   │
│   ├── models/
│   │   ├── __init__.py
│   │   ├── symptom.py         # Symptom SQLAlchemy model
│   │   ├── medicine.py        # Medicine SQLAlchemy model
│   │   └── mapping.py         # Mapping SQLAlchemy model
│   │
│   ├── schemas/
│   │   ├── __init__.py
│   │   ├── symptom.py         # Pydantic schemas for symptoms
│   │   ├── medicine.py        # Pydantic schemas for medicines
│   │   └── response.py        # Response schemas
│   │
│   └── services/
│       ├── __init__.py
│       ├── symptom_service.py      # Symptom business logic
│       ├── medicine_service.py     # Medicine business logic
│       └── suggestion_service.py   # Suggestion algorithm
│
├── tests/
│   ├── __init__.py
│   ├── test_api/
│   │   ├── test_symptoms.py
│   │   ├── test_medicines.py
│   │   └── test_suggestions.py
│   ├── test_services/
│   │   └── test_decision_engine.py
│   └── conftest.py            # Pytest configuration
│
├── .env.example
├── requirements.txt
└── README.md
```

---

## Setup Instructions

### 1. Environment Setup

```bash
# Create virtual environment
python -m venv venv

# Activate virtual environment
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

### 2. Requirements.txt

```txt
fastapi
uvicorn[standard]
sqlalchemy
pymysql
cryptography
pydantic
pydantic-settings
python-dotenv
python-multipart
alembic
pytest
pytest-asyncio
httpx
```

### 3. Environment Variables (.env)

```env
# Database URL Example
DATABASE_URL=mysql+pymysql://root:password@localhost:3306/healthcare_db

# API (will be used in the code)
API_V1_PREFIX=/api/v1
PROJECT_NAME="Smart Healthcare Assistant API"
DEBUG=True

# Security
SECRET_KEY=our_secret_key
ACCESS_TOKEN_EXPIRE_MINUTES=30

# CORS
ALLOWED_ORIGINS=http://localhost:3000,http://localhost:3001

# Pagination
DEFAULT_PAGE_SIZE=20
MAX_PAGE_SIZE=100
```

---

## Core Implementation

### 1. main.py - Application Entry Point

```python
# app/main.py

from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware
from app.core.config import settings
from app.api.endpoints import symptoms, medicines, suggestions

app = FastAPI(
    title=settings.PROJECT_NAME,
    version="1.0.0",
    description="API for Smart Healthcare Assistant - Symptom-based medicine suggestion system",
    docs_url="/docs",
    redoc_url="/redoc"
)

# CORS Configuration
app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.ALLOWED_ORIGINS.split(","),
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# Include routers
app.include_router(symptoms.router, prefix=f"{settings.API_V1_PREFIX}/symptoms", tags=["Symptoms"])
app.include_router(medicines.router, prefix=f"{settings.API_V1_PREFIX}/medicines", tags=["Medicines"])
app.include_router(suggestions.router, prefix=f"{settings.API_V1_PREFIX}/suggestions", tags=["Suggestions"])

@app.get("/")
async def root():
    return {
        "message": "Smart Healthcare Assistant API",
        "version": "1.0.0",
        "status": "active",
        "docs": "/docs"
    }

@app.get("/health")
async def health_check():
    return {
        "status": "healthy",
        "database": "connected"
    }
```

### 2. config.py - Configuration Management

```python
# app/core/config.py

from pydantic_settings import BaseSettings
from typing import List

class Settings(BaseSettings):
    # Database
    DATABASE_URL: str
    
    # API
    API_V1_PREFIX: str = "/api/v1"
    PROJECT_NAME: str = "Smart Healthcare Assistant API"
    DEBUG: bool = False
    
    # Security
    SECRET_KEY: str
    ALGORITHM: str = "HS256"
    ACCESS_TOKEN_EXPIRE_MINUTES: int = 30
    
    # CORS
    ALLOWED_ORIGINS: str
    
    # Pagination
    DEFAULT_PAGE_SIZE: int = 20
    MAX_PAGE_SIZE: int = 100
    
    class Config:
        env_file = ".env"

settings = Settings()
```

### 3. models/symptom.py - Symptom Database Model

```python
# app/models/symptom.py

from sqlalchemy import Column, Integer, String, ForeignKey, Boolean, Text
from sqlalchemy.orm import relationship
from app.core.database import Base

class Symptom(Base):
    __tablename__ = "symptoms"
    
    id = Column(Integer, primary_key=True, index=True)
    name = Column(String(100), nullable=False, index=True)
    description = Column(Text, nullable=True)
    parent_id = Column(Integer, ForeignKey("symptoms.id"), nullable=True)
    level = Column(Integer, default=1)  # 1=root, 2=severity, 3=additional
    is_terminal = Column(Boolean, default=False)  # Can this be a final selection?
    display_order = Column(Integer, default=0)  # For UI ordering
    
    # Relationships
    parent = relationship("Symptom", remote_side=[id], backref="children")
    medicine_mappings = relationship("SymptomMedicineMapping", back_populates="symptom")
    
    def __repr__(self):
        return f"<Symptom(id={self.id}, name='{self.name}', level={self.level})>"
```

### 4. models/medicine.py - Medicine Database Model

```python
# app/models/medicine.py

from sqlalchemy import Column, Integer, String, Text, Boolean, Float
from sqlalchemy.orm import relationship
from app.core.database import Base

class Medicine(Base):
    __tablename__ = "medicines"
    
    id = Column(Integer, primary_key=True, index=True)
    name = Column(String(200), nullable=False, index=True)
    generic_name = Column(String(200), nullable=True)
    category = Column(String(100), nullable=False, index=True)
    description = Column(Text, nullable=True)
    dosage_info = Column(Text, nullable=True)
    usage_instructions = Column(Text, nullable=True)
    warnings = Column(Text, nullable=True)
    is_active = Column(Boolean, default=True)
    is_otc = Column(Boolean, default=True)  # Over-the-counter
    
    # Relationships
    symptom_mappings = relationship("SymptomMedicineMapping", back_populates="medicine")
    
    def __repr__(self):
        return f"<Medicine(id={self.id}, name='{self.name}', category='{self.category}')>"
```

### 5. models/mapping.py - Symptom-Medicine Mapping

```python
# app/models/mapping.py

from sqlalchemy import Column, Integer, ForeignKey, Float, Text
from sqlalchemy.orm import relationship
from app.core.database import Base

class SymptomMedicineMapping(Base):
    __tablename__ = "symptom_medicine_mappings"
    
    id = Column(Integer, primary_key=True, index=True)
    symptom_id = Column(Integer, ForeignKey("symptoms.id"), nullable=False)
    medicine_id = Column(Integer, ForeignKey("medicines.id"), nullable=False)
    confidence_score = Column(Float, default=75.0)  # 0-100
    priority = Column(Integer, default=1)  # Lower = higher priority
    notes = Column(Text, nullable=True)
    
    # Relationships
    symptom = relationship("Symptom", back_populates="medicine_mappings")
    medicine = relationship("Medicine", back_populates="symptom_mappings")
    
    def __repr__(self):
        return f"<Mapping(symptom_id={self.symptom_id}, medicine_id={self.medicine_id}, confidence={self.confidence_score})>"


class SymptomCombination(Base):
    __tablename__ = "symptom_combinations"
    
    id = Column(Integer, primary_key=True, index=True)
    symptom_ids = Column(Text, nullable=False)  # JSON array as string: "[1,5,8]"
    condition_name = Column(String(200), nullable=False)
    description = Column(Text, nullable=True)
    confidence_boost = Column(Float, default=10.0)  # Additional confidence for this combination
    
    def __repr__(self):
        return f"<SymptomCombination(id={self.id}, condition='{self.condition_name}')>"
```

### 6. schemas/symptom.py - Pydantic Schemas

```python
# app/schemas/symptom.py

from pydantic import BaseModel, Field
from typing import Optional, List

class SymptomBase(BaseModel):
    name: str = Field(..., min_length=1, max_length=100)
    description: Optional[str] = None
    parent_id: Optional[int] = None
    level: int = Field(default=1, ge=1, le=3)
    is_terminal: bool = False
    display_order: int = 0

class SymptomCreate(SymptomBase):
    pass

class SymptomUpdate(BaseModel):
    name: Optional[str] = Field(None, min_length=1, max_length=100)
    description: Optional[str] = None
    is_terminal: Optional[bool] = None
    display_order: Optional[int] = None

class SymptomResponse(SymptomBase):
    id: int
    has_children: bool = False
    
    class Config:
        from_attributes = True

class SymptomTreeResponse(SymptomResponse):
    children: List['SymptomTreeResponse'] = []
    
    class Config:
        from_attributes = True
```

### 7. schemas/medicine.py - Medicine Schemas

```python
# app/schemas/medicine.py

from pydantic import BaseModel, Field
from typing import Optional

class MedicineBase(BaseModel):
    name: str = Field(..., min_length=1, max_length=200)
    generic_name: Optional[str] = None
    category: str = Field(..., min_length=1, max_length=100)
    description: Optional[str] = None
    dosage_info: Optional[str] = None
    usage_instructions: Optional[str] = None
    warnings: Optional[str] = None
    is_active: bool = True
    is_otc: bool = True

class MedicineCreate(MedicineBase):
    pass

class MedicineUpdate(BaseModel):
    name: Optional[str] = Field(None, min_length=1, max_length=200)
    generic_name: Optional[str] = None
    category: Optional[str] = None
    description: Optional[str] = None
    dosage_info: Optional[str] = None
    usage_instructions: Optional[str] = None
    warnings: Optional[str] = None
    is_active: Optional[bool] = None

class MedicineResponse(MedicineBase):
    id: int
    
    class Config:
        from_attributes = True
```

### 8. schemas/response.py - API Response Schemas

```python
# app/schemas/response.py

from pydantic import BaseModel, Field
from typing import List, Optional, Any
from app.schemas.medicine import MedicineResponse

class SuggestionRequest(BaseModel):
    symptom_ids: List[int] = Field(..., min_items=1, description="List of selected symptom IDs")

class MedicineSuggestion(MedicineResponse):
    confidence_score: float = Field(..., ge=0, le=100)
    priority: int
    reason: Optional[str] = None

class SuggestionResponse(BaseModel):
    condition: str
    description: Optional[str] = None
    suggestions: List[MedicineSuggestion]
    advice: List[str]
    warning: str = "This is for educational purposes only. Consult a healthcare professional before taking any medication."
    confidence: float = Field(..., ge=0, le=100)

class PaginatedResponse(BaseModel):
    items: List[Any]
    total: int
    page: int
    page_size: int
    pages: int

class ErrorResponse(BaseModel):
    error: str
    detail: Optional[str] = None
    code: Optional[str] = None
```

### 9. api/endpoints/symptoms.py - Symptom Endpoints

```python
# app/api/endpoints/symptoms.py

from fastapi import APIRouter, Depends, HTTPException, Query
from sqlalchemy.orm import Session
from typing import List
from app.api.dependencies import get_db
from app.schemas.symptom import SymptomResponse, SymptomTreeResponse
from app.services.symptom_service import SymptomService

router = APIRouter()

@router.get("/", response_model=List[SymptomResponse])
async def get_root_symptoms(
    db: Session = Depends(get_db),
    skip: int = Query(0, ge=0),
    limit: int = Query(20, ge=1, le=100)
):
    """
    Get root-level symptoms (level 1).
    These are the initial symptoms users can choose from.
    """
    service = SymptomService(db)
    symptoms = service.get_root_symptoms(skip=skip, limit=limit)
    
    return [
        SymptomResponse(
            **symptom.__dict__,
            has_children=len(symptom.children) > 0
        )
        for symptom in symptoms
    ]

@router.get("/{symptom_id}/children", response_model=List[SymptomResponse])
async def get_child_symptoms(
    symptom_id: int,
    db: Session = Depends(get_db)
):
    """
    Get child symptoms for a given parent symptom.
    Used for navigating the symptom decision tree.
    """
    service = SymptomService(db)
    
    # Verify parent exists
    parent = service.get_symptom_by_id(symptom_id)
    if not parent:
        raise HTTPException(status_code=404, detail="Parent symptom not found")
    
    children = service.get_child_symptoms(symptom_id)
    
    return [
        SymptomResponse(
            **child.__dict__,
            has_children=len(child.children) > 0
        )
        for child in children
    ]

@router.get("/{symptom_id}", response_model=SymptomResponse)
async def get_symptom(
    symptom_id: int,
    db: Session = Depends(get_db)
):
    """
    Get details of a specific symptom.
    """
    service = SymptomService(db)
    symptom = service.get_symptom_by_id(symptom_id)
    
    if not symptom:
        raise HTTPException(status_code=404, detail="Symptom not found")
    
    return SymptomResponse(
        **symptom.__dict__,
        has_children=len(symptom.children) > 0
    )

@router.get("/tree", response_model=List[SymptomTreeResponse])
async def get_symptom_tree(
    db: Session = Depends(get_db),
    max_depth: int = Query(3, ge=1, le=5)
):
    """
    Get complete symptom tree (for admin/debugging).
    """
    service = SymptomService(db)
    tree = service.get_symptom_tree(max_depth=max_depth)
    return tree
```

### 10. api/endpoints/medicines.py - Medicine Endpoints

```python
# app/api/endpoints/medicines.py

from fastapi import APIRouter, Depends, HTTPException, Query
from sqlalchemy.orm import Session
from typing import List, Optional
from app.api.dependencies import get_db
from app.schemas.medicine import MedicineResponse
from app.schemas.response import PaginatedResponse
from app.services.medicine_service import MedicineService

router = APIRouter()

@router.get("/", response_model=PaginatedResponse)
async def get_medicines(
    db: Session = Depends(get_db),
    page: int = Query(1, ge=1),
    page_size: int = Query(20, ge=1, le=100),
    category: Optional[str] = None,
    is_otc: Optional[bool] = None,
    search: Optional[str] = None
):
    """
    Get paginated list of medicines with optional filters.
    """
    service = MedicineService(db)
    
    medicines, total = service.get_medicines(
        page=page,
        page_size=page_size,
        category=category,
        is_otc=is_otc,
        search=search
    )
    
    return PaginatedResponse(
        items=[MedicineResponse(**med.__dict__) for med in medicines],
        total=total,
        page=page,
        page_size=page_size,
        pages=(total + page_size - 1) // page_size
    )

@router.get("/{medicine_id}", response_model=MedicineResponse)
async def get_medicine(
    medicine_id: int,
    db: Session = Depends(get_db)
):
    """
    Get details of a specific medicine.
    """
    service = MedicineService(db)
    medicine = service.get_medicine_by_id(medicine_id)
    
    if not medicine:
        raise HTTPException(status_code=404, detail="Medicine not found")
    
    return MedicineResponse(**medicine.__dict__)

@router.get("/categories/list")
async def get_categories(
    db: Session = Depends(get_db)
):
    """
    Get list of all medicine categories.
    """
    service = MedicineService(db)
    categories = service.get_categories()
    
    return {
        "categories": categories,
        "count": len(categories)
    }
```

### 11. api/endpoints/suggestions.py - Suggestion Engine

```python
# app/api/endpoints/suggestions.py

from fastapi import APIRouter, Depends, HTTPException, Body
from sqlalchemy.orm import Session
from typing import List
from app.api.dependencies import get_db
from app.schemas.response import SuggestionRequest, SuggestionResponse
from app.services.suggestion_service import SuggestionService

router = APIRouter()

@router.post("/evaluate", response_model=SuggestionResponse)
async def evaluate_symptoms(
    request: SuggestionRequest = Body(...),
    db: Session = Depends(get_db)
):
    """
    Evaluate selected symptoms and return medicine suggestions.
    
    This is the main endpoint that implements the decision tree logic.
    """
    service = SuggestionService(db)
    
    try:
        result = service.evaluate_symptoms(request.symptom_ids)
        return result
    except ValueError as e:
        raise HTTPException(status_code=400, detail=str(e))
    except Exception as e:
        raise HTTPException(status_code=500, detail="Internal server error")

@router.get("/next-step")
async def get_next_step(
    current_symptom_id: int,
    db: Session = Depends(get_db)
):
    """
    Get the next step in the symptom selection flow.
    Returns available options based on current selection.
    """
    service = SuggestionService(db)
    
    try:
        next_options = service.get_next_options(current_symptom_id)
        return {
            "current_symptom_id": current_symptom_id,
            "next_options": next_options,
            "can_complete": len(next_options) == 0
        }
    except ValueError as e:
        raise HTTPException(status_code=404, detail=str(e))
```

### 12. services/symptom_service.py - Symptom Business Logic

```python
# app/services/symptom_service.py

from sqlalchemy.orm import Session
from sqlalchemy import and_
from typing import List, Optional
from app.models.symptom import Symptom

class SymptomService:
    def __init__(self, db: Session):
        self.db = db
    
    def get_root_symptoms(self, skip: int = 0, limit: int = 20) -> List[Symptom]:
        """Get root-level symptoms (parent_id is NULL)"""
        return (
            self.db.query(Symptom)
            .filter(Symptom.parent_id.is_(None))
            .order_by(Symptom.display_order, Symptom.name)
            .offset(skip)
            .limit(limit)
            .all()
        )
    
    def get_child_symptoms(self, parent_id: int) -> List[Symptom]:
        """Get direct children of a symptom"""
        return (
            self.db.query(Symptom)
            .filter(Symptom.parent_id == parent_id)
            .order_by(Symptom.display_order, Symptom.name)
            .all()
        )
    
    def get_symptom_by_id(self, symptom_id: int) -> Optional[Symptom]:
        """Get a single symptom by ID"""
        return self.db.query(Symptom).filter(Symptom.id == symptom_id).first()
    
    def get_symptom_tree(self, max_depth: int = 3) -> List[dict]:
        """Build complete symptom tree (recursive)"""
        def build_tree(parent_id: Optional[int], current_depth: int) -> List[dict]:
            if current_depth > max_depth:
                return []
            
            query = self.db.query(Symptom)
            if parent_id is None:
                query = query.filter(Symptom.parent_id.is_(None))
            else:
                query = query.filter(Symptom.parent_id == parent_id)
            
            symptoms = query.order_by(Symptom.display_order, Symptom.name).all()
            
            result = []
            for symptom in symptoms:
                node = {
                    "id": symptom.id,
                    "name": symptom.name,
                    "description": symptom.description,
                    "level": symptom.level,
                    "is_terminal": symptom.is_terminal,
                    "children": build_tree(symptom.id, current_depth + 1)
                }
                result.append(node)
            
            return result
        
        return build_tree(None, 1)
    
    def get_symptoms_by_ids(self, symptom_ids: List[int]) -> List[Symptom]:
        """Get multiple symptoms by their IDs"""
        return self.db.query(Symptom).filter(Symptom.id.in_(symptom_ids)).all()
```

### 13. services/medicine_service.py - Medicine Business Logic

```python
# app/services/medicine_service.py

from sqlalchemy.orm import Session
from sqlalchemy import or_
from typing import List, Optional, Tuple
from app.models.medicine import Medicine

class MedicineService:
    def __init__(self, db: Session):
        self.db = db
    
    def get_medicines(
        self,
        page: int = 1,
        page_size: int = 20,
        category: Optional[str] = None,
        is_otc: Optional[bool] = None,
        search: Optional[str] = None
    ) -> Tuple[List[Medicine], int]:
        """
        Get paginated medicines with filters.
        Returns (medicines, total_count)
        """
        query = self.db.query(Medicine).filter(Medicine.is_active == True)
        
        if category:
            query = query.filter(Medicine.category == category)
        
        if is_otc is not None:
            query = query.filter(Medicine.is_otc == is_otc)
        
        if search:
            search_pattern = f"%{search}%"
            query = query.filter(
                or_(
                    Medicine.name.ilike(search_pattern),
                    Medicine.generic_name.ilike(search_pattern),
                    Medicine.description.ilike(search_pattern)
                )
            )
        
        total = query.count()
        
        medicines = (
            query
            .order_by(Medicine.name)
            .offset((page - 1) * page_size)
            .limit(page_size)
            .all()
        )
        
        return medicines, total
    
    def get_medicine_by_id(self, medicine_id: int) -> Optional[Medicine]:
        """Get a single medicine by ID"""
        return (
            self.db.query(Medicine)
            .filter(Medicine.id == medicine_id, Medicine.is_active == True)
            .first()
        )
    
    def get_categories(self) -> List[str]:
        """Get list of all unique medicine categories"""
        result = (
            self.db.query(Medicine.category)
            .filter(Medicine.is_active == True)
            .distinct()
            .order_by(Medicine.category)
            .all()
        )
        return [row[0] for row in result]
    
    def get_medicines_by_ids(self, medicine_ids: List[int]) -> List[Medicine]:
        """Get multiple medicines by their IDs"""
        return (
            self.db.query(Medicine)
            .filter(Medicine.id.in_(medicine_ids), Medicine.is_active == True)
            .all()
        )
```

### 14. services/suggestion_service.py - Core Decision Engine

```python
# app/services/suggestion_service.py

from sqlalchemy.orm import Session
from sqlalchemy import and_, func
from typing import List, Dict, Any
from collections import defaultdict
import json
from app.models.symptom import Symptom
from app.models.medicine import Medicine
from app.models.mapping import SymptomMedicineMapping, SymptomCombination
from app.schemas.response import SuggestionResponse, MedicineSuggestion

class SuggestionService:
    def __init__(self, db: Session):
        self.db = db
    
    def evaluate_symptoms(self, symptom_ids: List[int]) -> SuggestionResponse:
        """
        Main decision engine: evaluate symptoms and return medicine suggestions.
        
        Algorithm:
        1. Validate symptom IDs
        2. Check for known symptom combinations
        3. Calculate confidence scores for each medicine
        4. Rank medicines by confidence
        5. Generate advice
        6. Return structured response
        """
        if not symptom_ids:
            raise ValueError("At least one symptom must be provided")
        
        # 1. Validate and get symptoms
        symptoms = self.db.query(Symptom).filter(Symptom.id.in_(symptom_ids)).all()
        
        if len(symptoms) != len(symptom_ids):
            raise ValueError("One or more invalid symptom IDs")
        
        # 2. Check for known combinations
        condition_info = self._check_combinations(symptom_ids)
        
        # 3. Get medicine scores
        medicine_scores = self._calculate_medicine_scores(symptom_ids, condition_info)
        
        # 4. Sort and get top medicines
        sorted_medicines = sorted(
            medicine_scores.items(),
            key=lambda x: (-x[1]["score"], x[1]["priority"])
        )
        
        top_medicines = sorted_medicines[:5]  # Top 5 suggestions
        
        # 5. Build response
        suggestions = []
        for med_id, data in top_medicines:
            medicine = self.db.query(Medicine).filter(Medicine.id == med_id).first()
            if medicine:
                suggestions.append(
                    MedicineSuggestion(
                        **medicine.__dict__,
                        confidence_score=data["score"],
                        priority=data["priority"],
                        reason=data.get("reason")
                    )
                )
        
        # 6. Generate advice
        advice = self._generate_advice(symptoms)
        
        # 7. Calculate overall confidence
        avg_confidence = sum(s.confidence_score for s in suggestions) / len(suggestions) if suggestions else 0
        
        return SuggestionResponse(
            condition=condition_info.get("name", self._generate_condition_name(symptoms)),
            description=condition_info.get("description"),
            suggestions=suggestions,
            advice=advice,
            confidence=round(avg_confidence, 2)
        )
    
    def _check_combinations(self, symptom_ids: List[int]) -> Dict[str, Any]:
        """Check if symptom combination matches a known condition"""
        symptom_ids_sorted = sorted(symptom_ids)
        symptom_ids_json = json.dumps(symptom_ids_sorted)
        
        combination = (
            self.db.query(SymptomCombination)
            .filter(SymptomCombination.symptom_ids == symptom_ids_json)
            .first()
        )
        
        if combination:
            return {
                "name": combination.condition_name,
                "description": combination.description,
                "boost": combination.confidence_boost
            }
        
        return {"boost": 0}
    
    def _calculate_medicine_scores(
        self,
        symptom_ids: List[int],
        condition_info: Dict[str, Any]
    ) -> Dict[int, Dict[str, Any]]:
        """
        Calculate confidence scores for medicines based on symptoms.
        
        Returns: {medicine_id: {"score": float, "priority": int, "reason": str}}
        """
        # Get all mappings for these symptoms
        mappings = (
            self.db.query(SymptomMedicineMapping)
            .filter(SymptomMedicineMapping.symptom_id.in_(symptom_ids))
            .all()
        )
        
        # Aggregate scores by medicine
        medicine_data = defaultdict(lambda: {
            "score": 0,
            "priority": 999,
            "count": 0,
            "reasons": []
        })
        
        for mapping in mappings:
            med_id = mapping.medicine_id
            medicine_data[med_id]["score"] += mapping.confidence_score
            medicine_data[med_id]["priority"] = min(
                medicine_data[med_id]["priority"],
                mapping.priority
            )
            medicine_data[med_id]["count"] += 1
            if mapping.notes:
                medicine_data[med_id]["reasons"].append(mapping.notes)
        
        # Apply combination boost
        boost = condition_info.get("boost", 0)
        
        # Normalize scores
        result = {}
        for med_id, data in medicine_data.items():
            # Average the scores and apply boost
            avg_score = data["score"] / data["count"]
            final_score = min(100, avg_score + boost)
            
            # Bonus for matching more symptoms
            coverage_bonus = (data["count"] / len(symptom_ids)) * 10
            final_score = min(100, final_score + coverage_bonus)
            
            result[med_id] = {
                "score": round(final_score, 2),
                "priority": data["priority"],
                "reason": " | ".join(data["reasons"][:2]) if data["reasons"] else None
            }
        
        return result
    
    def _generate_condition_name(self, symptoms: List[Symptom]) -> str:
        """Generate a descriptive condition name from symptoms"""
        if len(symptoms) == 1:
            return symptoms[0].name
        elif len(symptoms) == 2:
            return f"{symptoms[0].name} with {symptoms[1].name}"
        else:
            primary = symptoms[0].name
            additional = f"{len(symptoms) - 1} additional symptoms"
            return f"{primary} with {additional}"
    
    def _generate_advice(self, symptoms: List[Symptom]) -> List[str]:
        """Generate general health advice based on symptoms"""
        advice = [
            "Rest and stay hydrated",
            "Monitor your symptoms regularly"
        ]
        
        # Add symptom-specific advice
        symptom_names = [s.name.lower() for s in symptoms]
        
        if "fever" in symptom_names:
            advice.append("Keep track of your temperature")
            advice.append("Use cold compress if needed")
        
        if "headache" in symptom_names:
            advice.append("Avoid bright lights and loud noises")
            advice.append("Try to rest in a quiet environment")
        
        if "cough" in symptom_names:
            advice.append("Stay in a humid environment")
            advice.append("Avoid irritants and smoke")
        
        advice.append("Consult a doctor if symptoms persist beyond 3 days or worsen")
        
        return advice
    
    def get_next_options(self, current_symptom_id: int) -> List[Dict[str, Any]]:
        """Get next available options in the symptom flow"""
        symptom = self.db.query(Symptom).filter(Symptom.id == current_symptom_id).first()
        
        if not symptom:
            raise ValueError("Symptom not found")
        
        # Get children
        children = (
            self.db.query(Symptom)
            .filter(Symptom.parent_id == current_symptom_id)
            .order_by(Symptom.display_order, Symptom.name)
            .all()
        )
        
        return [
            {
                "id": child.id,
                "name": child.name,
                "description": child.description,
                "is_terminal": child.is_terminal
            }
            for child in children
        ]
```

### 15. api/dependencies.py - Dependency Injection

```python
# app/api/dependencies.py

from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker, Session
from sqlalchemy.ext.declarative import declarative_base
from app.core.config import settings

# Create engine
engine = create_engine(
    settings.DATABASE_URL,
    pool_pre_ping=True,
    pool_size=10,
    max_overflow=20
)

# Create session factory
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

# Base class for models
Base = declarative_base()

def get_db() -> Session:
    """
    Dependency for getting database session.
    Automatically closes session after request.
    """
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

---

## Testing

### conftest.py - Test Configuration

```python
# tests/conftest.py

import pytest
from fastapi.testclient import TestClient
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from app.main import app
from app.api.dependencies import get_db, Base

# Test database
TEST_DATABASE_URL = "mysql+pymysql://root:password@localhost:3306/healthcare_test_db"

engine = create_engine(TEST_DATABASE_URL)
TestingSessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

@pytest.fixture(scope="function")
def db():
    Base.metadata.create_all(bind=engine)
    db = TestingSessionLocal()
    try:
        yield db
    finally:
        db.close()
        Base.metadata.drop_all(bind=engine)

@pytest.fixture(scope="function")
def client(db):
    def override_get_db():
        try:
            yield db
        finally:
            pass
    
    app.dependency_overrides[get_db] = override_get_db
    yield TestClient(app)
    app.dependency_overrides.clear()
```

### Example Test File

```python
# tests/test_api/test_symptoms.py

def test_get_root_symptoms(client, db):
    # Create test data
    # ... add symptoms to db
    
    response = client.get("/api/v1/symptoms/")
    assert response.status_code == 200
    data = response.json()
    assert len(data) > 0
    assert "id" in data[0]
    assert "name" in data[0]

def test_get_child_symptoms(client, db):
    # Test child symptom retrieval
    pass

def test_evaluate_symptoms(client, db):
    # Test suggestion engine
    pass
```

---

## Running the Application

```bash
# Development
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

# Production
gunicorn app.main:app -w 4 -k uvicorn.workers.UvicornWorker --bind 0.0.0.0:8000
```

---

## API Documentation

Once running, access:
- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

---

## Key Implementation Tips

1. **Always validate input** - Use Pydantic schemas
2. **Handle errors gracefully** - Return meaningful error messages
3. **Log important events** - Use Python logging
4. **Optimize database queries** - Use eager loading where appropriate
5. **Write tests first** - TDD approach
6. **Document your code** - Clear docstrings
7. **Use type hints** - Makes code more maintainable

---