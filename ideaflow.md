# Smart Healthcare Assistant
## Symptom-Based Medicine Suggestion System

### Project Overview
A healthcare-focused web application that helps users identify common minor health issues and suggests commonly used medicines based on their symptoms through a structured, option-based flow.

---

## Team Structure

| Team Member | Role | Responsibility |
|------------|------|----------------|
| **Rishab** | Backend Developer | FastAPI, Project Logic, API Development |
| **Divyansh** | Database Engineer | MySQL, Schema Design, Data Management |
| **Divyam** | Frontend Developer | React, UI/UX, User Interface |

---

## System Architecture
 
```
┌─────────────────┐
│   Frontend      │
│   (React)       │
└────────┬────────┘
         │ REST API (JSON)
         │
┌────────▼────────┐
│   Backend       │
│   (FastAPI)     │
└────────┬────────┘
         │ SQLAlchemy ORM
         │
┌────────▼────────┐
│   Database      │
│   (MySQL)       │
└─────────────────┘
```
 
---

## Technology Stack

### Backend (Rishab)
- **Framework**: FastAPI
- **Language**: Python
- **ORM**: SQLAlchemy
- **CORS**: FastAPI CORS middleware

### Database (Divyansh)
- **RDBMS**: MySQL
- **Migration Tool**: Alembic
- **Connection Pool**: SQLAlchemy connection pooling
- **Backup Strategy**: mysqldump + automated backups

### Frontend (Divyam)
- **Framework**: React
- **Language**: TypeScript
- **Styling**: Tailwind CSS
- **State Management**: React Context API / Redux
- **HTTP Client**: Axios

---

## Core Features

### 1. **Option-Based Symptom Selection**
- No free-text input
- Predefined symptom options
- Multi-step guided flow
- Decision tree navigation

### 2. **Decision Tree Logic (Rule-Based Engine)**
- Step-by-step symptom refinement
- Conditional branching based on selections
- Dynamic next-step calculation
- Confidence scoring for suggestions

### 3. **Medicine Suggestion System**
- Symptom-to-medicine mapping
- Dosage category information
- Usage context and warnings
- Alternative medicine suggestions

### 4. **Safety & Disclaimer Layer**
- Prominent disclaimers on every page
- Educational purpose notice
- "Consult a doctor" reminders
- Emergency condition warnings

### 5. **Scalable Dataset**
- Initial: ~100 medicines
- Expandable architecture
- Easy data import/export
- Version control for medical data

---

## Project Structure
 
```
smart-healthcare-assistant/
│
├── backend/                    # Rishab's workspace
│   ├── app/
│   │   ├── api/
│   │   │   ├── __init__.py
│   │   │   ├── endpoints/
│   │   │   │   ├── symptoms.py
│   │   │   │   ├── medicines.py
│   │   │   │   └── suggestions.py
│   │   │   └── dependencies.py
│   │   ├── core/
│   │   │   ├── config.py
│   │   │   ├── security.py
│   │   │   └── decision_engine.py
│   │   ├── models/
│   │   │   ├── symptom.py
│   │   │   ├── medicine.py
│   │   │   └── mapping.py
│   │   ├── schemas/
│   │   │   ├── symptom.py
│   │   │   ├── medicine.py
│   │   │   └── response.py
│   │   ├── services/
│   │   │   ├── symptom_service.py
│   │   │   ├── medicine_service.py
│   │   │   └── suggestion_service.py
│   │   └── main.py
│   ├── tests/
│   ├── requirements.txt
│   └── README.md
│
├── database/                   # Divyansh's workspace
│   ├── migrations/
│   │   └── alembic/
│   ├── scripts/
│   │   ├── init_db.sql
│   │   ├── seed_data.sql
│   │   └── backup.sh
│   ├── schema/
│   │   ├── tables.sql
│   │   ├── indexes.sql
│   │   └── constraints.sql
│   ├── data/
│   │   ├── symptoms.csv
│   │   ├── medicines.csv
│   │   └── mappings.csv
│   └── README.md
│
├── frontend/                   # Divyam's workspace
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   │   ├── SymptomSelector/
│   │   │   ├── MedicineSuggestion/
│   │   │   ├── Disclaimer/
│   │   │   └── Layout/
│   │   ├── pages/
│   │   │   ├── Home.tsx
│   │   │   ├── SymptomFlow.tsx
│   │   │   └── Results.tsx
│   │   ├── services/
│   │   │   └── api.ts
│   │   ├── types/
│   │   │   └── index.ts
│   │   ├── utils/
│   │   │   └── helpers.ts
│   │   ├── App.tsx
│   │   └── index.tsx
│   ├── package.json
│   └── README.md
│
├── docs/                       # Shared documentation
│   ├── API_DOCUMENTATION.md
│   ├── DATABASE_SCHEMA.md
│   ├── FRONTEND_GUIDE.md
│   ├── DEPLOYMENT.md
│   └── TESTING.md
│
├── docker-compose.yml
└── README.md
```
 
---

## User Workflow
 
```
1. User Opens App
         ↓
2. Selects Primary Symptom
   (e.g., "Fever")
         ↓
3. System Shows Next Level Options
   (e.g., "Mild Fever", "High Fever")
         ↓
4. User Selects Severity
         ↓
5. System Shows Additional Symptoms
   (e.g., "Headache?", "Body Pain?")
         ↓
6. User Selects Additional Symptoms (Optional)
         ↓
7. System Evaluates Selection
         ↓
8. Backend Returns Medicine Suggestions
         ↓
9. Frontend Displays Results + Disclaimers
         ↓
10. User Can Start New Search or Get More Info
```
 
---

## Example Flow
 
**User Selection Path:**
```
Fever → Mild → Headache (Yes) → Body Pain (No)
```

**System Output:**
```json
{
  "condition": "Mild Fever with Headache",
  "suggestions": [
    {
      "name": "Paracetamol 500mg",
      "usage": "Commonly used for mild fever and headache",
      "dosage": "1-2 tablets every 4-6 hours (max 8 tablets/day)",
      "category": "Antipyretic/Analgesic"
    },
    {
      "name": "Ibuprofen 400mg",
      "usage": "Alternative for fever and pain relief",
      "dosage": "1 tablet every 6-8 hours with food",
      "category": "NSAID"
    }
  ],
  "advice": [
    "Rest and stay hydrated",
    "Monitor temperature regularly",
    "Consult doctor if fever persists beyond 3 days"
  ],
  "warning": "This is for educational purposes only. Consult a healthcare professional."
}
```

---

## API Endpoints

### Symptoms
- `GET /api/v1/symptoms` - Get root-level symptoms
- `GET /api/v1/symptoms/{id}/children` - Get child symptoms
- `GET /api/v1/symptoms/{id}` - Get symptom details

### Decision Flow
- `POST /api/v1/evaluate` - Evaluate symptom selections
- `GET /api/v1/next-step` - Get next options based on current state

### Medicines
- `GET /api/v1/medicines` - Get all medicines (paginated)
- `GET /api/v1/medicines/{id}` - Get medicine details
- `GET /api/v1/suggest` - Get medicine suggestions based on symptom IDs

### Health Check
- `GET /health` - API health status
- `GET /api/v1/info` - API version and info

---

## Database Schema (Overview)

### Core Tables

**symptoms**
```sql
- id (PK)
- name
- description
- parent_id (FK to symptoms.id)
- level (int: 1=root, 2=severity, 3=additional)
- is_terminal (boolean)
```

**medicines**
```sql
- id (PK)
- name
- generic_name
- category
- description
- dosage_info
- usage_instructions
- warnings
- is_active (boolean)
```

**symptom_medicine_mappings**
```sql
- id (PK)
- symptom_id (FK)
- medicine_id (FK)
- confidence_score (0-100)
- priority (int)
```

**symptom_combinations**
```sql
- id (PK)
- combination_json (JSON array of symptom IDs)
- condition_name
- description
```

---

## Safety & Compliance

### Disclaimers Required
1. **Homepage**: "For educational purposes only"
2. **Results Page**: "Consult a healthcare professional before taking any medication"
3. **Every API Response**: Include disclaimer field
4. **Footer**: Medical advice limitation notice

### Excluded Conditions
- Emergency conditions (heart attack, stroke, severe bleeding)
- Chronic diseases requiring specialist care
- Conditions requiring immediate medical attention
- Pregnancy-related symptoms
- Children under 2 years

### Data Validation
- Input sanitization
- Rate limiting
- SQL injection prevention
- XSS protection

---

## Getting Started

### Prerequisites
- Python
- Node.js
- MySQL
- Git

### Quick Setup

1. **Clone Repository**
```bash
git clone <repository-url>
cd smart-healthcare-assistant
```

2. **Database Setup** (Divyansh)
```bash
cd database
mysql -u root -p < scripts/init_db.sql
mysql -u root -p healthcare_db < scripts/seed_data.sql
```

3. **Backend Setup** (Rishab)
```bash
cd backend
python -m venv venv
source venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

4. **Frontend Setup** (Divyam)
```bash
cd frontend
npm install
npm start
```

---

## Testing Strategy

### Backend Tests (Rishab)
- Unit tests for decision engine
- API endpoint tests
- Integration tests with database
- Load testing

### Database Tests (Divyansh)
- Schema validation
- Data integrity checks
- Query performance testing
- Backup/restore tests

### Frontend Tests (Divyam)
- Component unit tests
- Integration tests
- E2E tests with Cypress
- Accessibility tests

---

## Future Enhancements

### Phase 2
- AI-based symptom analysis
- Personalized recommendations
- User profiles and history
- Severity detection algorithm

### Phase 3
- Integration with pharmacy APIs
- Telemedicine consultation booking
- Multi-language support
- Mobile app (React Native)

### Phase 4
- Machine learning for better suggestions
- Drug interaction checker
- Allergy tracking
- Wearable device integration

---

## Development Guidelines

### Code Standards
- Follow PEP 8 (Python)
- ESLint + Prettier (TypeScript)
- Meaningful commit messages
- Code review required for merges

### Git Workflow
- `main` - Production-ready code
- `develop` - Integration branch
- `feature/*` - New features
- `bugfix/*` - Bug fixes

### Documentation
- API documentation (Swagger)
- Code comments for complex logic
- README updates with each feature
- Changelog maintenance

---

## Collaboration

### Communication Channels
- Daily standups
- Code reviews
- Shared documentation
- Issue tracking

### Team Responsibilities

**Rishab (Backend)**
- API development and testing
- Business logic implementation
- Performance optimization
- API documentation

**Divyansh (Database)**
- Schema design and optimization
- Data seeding and migration
- Query optimization
- Backup strategies

**Divyam (Frontend)**
- UI/UX implementation
- State management
- API integration
- Responsive design

---

## Support & Resources

### Documentation Links
- FastAPI: https://fastapi.tiangolo.com/
- React: https://react.dev/
- MySQL: https://dev.mysql.com/doc/
- SQLAlchemy: https://www.sqlalchemy.org/

### Medical Data Sources
- WHO essential medicines list
- Common OTC medications
- Symptom databases (validated)

---

## Legal & Ethical Considerations

1. **Not a Medical Device**: This application is not certified as a medical device
2. **No Liability**: For informational purposes only
3. **Data Privacy**: No storage of personal health information
4. **Transparency**: Clear about limitations
5. **Professional Guidance**: Always recommend consulting healthcare providers

---

## License
[Will be decided by us later]

---

## Acknowledgments
- Medical advisory from healthcare professionals
- Open source community
- Testing volunteers

---

**Last Updated**: 2025-10-19
**Version**: 1.0.0
**Status**: In Development