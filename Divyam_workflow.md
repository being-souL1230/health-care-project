# Frontend Development Guide - Divyam
## Smart Healthcare Assistant Frontend

---

## Your Responsibilities

As the frontend developer, you will:
1. Build the React application with TypeScript
2. Create reusable UI components
3. Implement the symptom selection flow
4. Display medicine suggestions clearly
5. Ensure responsive design (mobile + desktop)
6. Integrate with backend APIs
7. Handle loading states and errors gracefully
8. Create an intuitive user experience

---

## Frontend Project Structure

```
frontend/
├── public/
│   ├── index.html
│   ├── manifest.json
│   └── favicon.ico
│
├── src/
│   ├── components/
│   │   ├── Layout/
│   │   │   ├── Header.tsx
│   │   │   ├── Footer.tsx
│   │   │   └── Layout.tsx
│   │   ├── Disclaimer/
│   │   │   ├── DisclaimerBanner.tsx
│   │   │   └── DisclaimerModal.tsx
│   │   ├── SymptomSelector/
│   │   │   ├── SymptomCard.tsx
│   │   │   ├── SymptomList.tsx
│   │   │   └── SymptomBreadcrumb.tsx
│   │   ├── MedicineSuggestion/
│   │   │   ├── MedicineCard.tsx
│   │   │   ├── MedicineList.tsx
│   │   │   └── AdviceSection.tsx
│   │   ├── Common/
│   │   │   ├── Button.tsx
│   │   │   ├── Card.tsx
│   │   │   ├── Loading.tsx
│   │   │   └── ErrorMessage.tsx
│   │   └── icons/
│   │       └── index.tsx
│   │
│   ├── pages/
│   │   ├── HomePage.tsx
│   │   ├── SymptomFlow.tsx
│   │   ├── ResultsPage.tsx
│   │   └── NotFoundPage.tsx
│   │
│   ├── services/
│   │   ├── api.ts              # API client
│   │   └── symptomService.ts   # Symptom-related API calls
│   │
│   ├── types/
│   │   ├── index.ts            # All TypeScript interfaces
│   │   └── api.ts              # API response types
│   │
│   ├── utils/
│   │   ├── helpers.ts
│   │   └── constants.ts
│   │
│   ├── hooks/
│   │   ├── useSymptoms.ts
│   │   ├── useMedicines.ts
│   │   └── useLocalStorage.ts
│   │
│   ├── context/
│   │   └── SymptomContext.tsx
│   │
│   ├── styles/
│   │   ├── index.css
│   │   └── tailwind.css
│   │
│   ├── App.tsx
│   ├── index.tsx
│   └── setupTests.ts
│
├── .env.example
├── .gitignore
├── package.json
├── tsconfig.json
├── tailwind.config.js
└── README.md
```

---

## Getting Started

### 1. Initialize Project

```bash
# Create React app with TypeScript
npx create-react-app healthcare-frontend --template typescript

cd healthcare-frontend

# Install dependencies
npm install axios react-router-dom
npm install -D @types/react-router-dom

# Install Tailwind CSS (or Material-UI - your choice)
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p

# Install additional utilities
npm install clsx
npm install react-icons
```

### 2. Configuration Files

#### package.json

```json
{
  "name": "smart-healthcare-assistant",
  "version": "1.0.0",
  "private": true,
  "dependencies": {
    "axios": "^1.6.2",
    "clsx": "^2.0.0",
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "react-icons": "^4.12.0",
    "react-router-dom": "^6.20.1",
    "react-scripts": "5.0.1",
    "typescript": "^4.9.5"
  },
  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject"
  },
  "eslintConfig": {
    "extends": [
      "react-app"
    ]
  },
  "browserslist": {
    "production": [
      ">0.2%",
      "not dead",
      "not op_mini all"
    ],
    "development": [
      "last 1 chrome version",
      "last 1 firefox version",
      "last 1 safari version"
    ]
  }
}
```

#### .env.example

```env
REACT_APP_API_URL=http://localhost:8000/api/v1
REACT_APP_API_TIMEOUT=10000
```

#### tsconfig.json

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "jsx": "react-jsx",
    "module": "ESNext",
    "moduleResolution": "node",
    "resolveJsonModule": true,
    "allowJs": true,
    "noEmit": true,
    "isolatedModules": true,
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "baseUrl": "src",
    "paths": {
      "@/*": ["*"]
    }
  },
  "include": ["src"]
}
```

---

## TypeScript Types & Interfaces

### src/types/index.ts

```typescript
// Core data models

export interface Symptom {
  id: number;
  name: string;
  description: string | null;
  parent_id: number | null;
  level: number;
  is_terminal: boolean;
  display_order: number;
  has_children: boolean;
}

export interface Medicine {
  id: number;
  name: string;
  generic_name: string | null;
  category: string;
  description: string | null;
  dosage_info: string | null;
  usage_instructions: string | null;
  warnings: string | null;
  is_active: boolean;
  is_otc: boolean;
}

export interface MedicineSuggestion extends Medicine {
  confidence_score: number;
  priority: number;
  reason: string | null;
}

export interface SuggestionResponse {
  condition: string;
  description: string | null;
  suggestions: MedicineSuggestion[];
  advice: string[];
  warning: string;
  confidence: number;
}

export interface SymptomSelection {
  id: number;
  name: string;
  level: number;
}

// API Response types
export interface ApiResponse<T> {
  data: T;
  status: number;
  message?: string;
}

export interface ApiError {
  error: string;
  detail?: string;
  code?: string;
}

// Pagination
export interface PaginatedResponse<T> {
  items: T[];
  total: number;
  page: number;
  page_size: number;
  pages: number;
}
```

---

## API Service Layer

### src/services/api.ts

```typescript
import axios, { AxiosInstance, AxiosError } from 'axios';

const API_URL = process.env.REACT_APP_API_URL || 'http://localhost:8000/api/v1';
const API_TIMEOUT = Number(process.env.REACT_APP_API_TIMEOUT) || 10000;

class ApiClient {
  private client: AxiosInstance;

  constructor() {
    this.client = axios.create({
      baseURL: API_URL,
      timeout: API_TIMEOUT,
      headers: {
        'Content-Type': 'application/json',
      },
    });

    // Request interceptor
    this.client.interceptors.request.use(
      (config) => {
        // Add any auth tokens here if needed
        return config;
      },
      (error) => {
        return Promise.reject(error);
      }
    );

    // Response interceptor
    this.client.interceptors.response.use(
      (response) => response,
      (error: AxiosError) => {
        if (error.response) {
          // Server responded with error
          console.error('API Error:', error.response.data);
        } else if (error.request) {
          // Request made but no response
          console.error('Network Error:', error.message);
        } else {
          console.error('Error:', error.message);
        }
        return Promise.reject(error);
      }
    );
  }

  // GET request
  async get<T>(url: string, params?: any): Promise<T> {
    const response = await this.client.get<T>(url, { params });
    return response.data;
  }

  // POST request
  async post<T>(url: string, data?: any): Promise<T> {
    const response = await this.client.post<T>(url, data);
    return response.data;
  }

  // PUT request
  async put<T>(url: string, data?: any): Promise<T> {
    const response = await this.client.put<T>(url, data);
    return response.data;
  }

  // DELETE request
  async delete<T>(url: string): Promise<T> {
    const response = await this.client.delete<T>(url);
    return response.data;
  }
}

export const apiClient = new ApiClient();
```

### src/services/symptomService.ts

```typescript
import { apiClient } from './api';
import { Symptom, SuggestionResponse } from '@/types';

export const symptomService = {
  // Get root-level symptoms
  getRootSymptoms: async (): Promise<Symptom[]> => {
    return apiClient.get<Symptom[]>('/symptoms');
  },

  // Get child symptoms
  getChildSymptoms: async (parentId: number): Promise<Symptom[]> => {
    return apiClient.get<Symptom[]>(`/symptoms/${parentId}/children`);
  },

  // Get symptom details
  getSymptomById: async (id: number): Promise<Symptom> => {
    return apiClient.get<Symptom>(`/symptoms/${id}`);
  },

  // Evaluate symptoms and get suggestions
  evaluateSymptoms: async (symptomIds: number[]): Promise<SuggestionResponse> => {
    return apiClient.post<SuggestionResponse>('/suggestions/evaluate', {
      symptom_ids: symptomIds,
    });
  },

  // Get next step options
  getNextStep: async (currentSymptomId: number): Promise<any> => {
    return apiClient.get<any>(`/suggestions/next-step`, {
      params: { current_symptom_id: currentSymptomId },
    });
  },
};
```

---

## React Components

### Layout Components

#### src/components/Layout/Header.tsx

```typescript
import React from 'react';
import { Link } from 'react-router-dom';
import { FaHeartbeat } from 'react-icons/fa';

const Header: React.FC = () => {
  return (
    <header className="bg-blue-600 text-white shadow-lg">
      <div className="container mx-auto px-4 py-4">
        <div className="flex items-center justify-between">
          <Link to="/" className="flex items-center space-x-2">
            <FaHeartbeat className="text-3xl" />
            <div>
              <h1 className="text-2xl font-bold">Smart Healthcare Assistant</h1>
              <p className="text-sm text-blue-100">Symptom-Based Medicine Suggestions</p>
            </div>
          </Link>
          <nav>
            <Link to="/" className="hover:text-blue-200 transition">
              Home
            </Link>
          </nav>
        </div>
      </div>
    </header>
  );
};

export default Header;
```

#### src/components/Layout/Footer.tsx

```typescript
import React from 'react';

const Footer: React.FC = () => {
  return (
    <footer className="bg-gray-800 text-white py-6 mt-auto">
      <div className="container mx-auto px-4">
        <div className="text-center">
          <p className="text-yellow-400 font-semibold mb-2">
             IMPORTANT DISCLAIMER
          </p>
          <p className="text-sm text-gray-300 mb-2">
            This application is for educational and informational purposes only.
          </p>
          <p className="text-sm text-gray-300 mb-2">
            It is NOT a substitute for professional medical advice, diagnosis, or treatment.
          </p>
          <p className="text-sm text-gray-300">
            Always consult a qualified healthcare provider for medical concerns.
          </p>
          <div className="mt-4 text-xs text-gray-400">
            © 2024 Smart Healthcare Assistant | Built by Rishab, Divyansh & Divyam
          </div>
        </div>
      </div>
    </footer>
  );
};

export default Footer;
```

#### src/components/Layout/Layout.tsx

```typescript
import React from 'react';
import Header from './Header';
import Footer from './Footer';
import DisclaimerBanner from '../Disclaimer/DisclaimerBanner';

interface LayoutProps {
  children: React.ReactNode;
}

const Layout: React.FC<LayoutProps> = ({ children }) => {
  return (
    <div className="flex flex-col min-h-screen bg-gray-50">
      <Header />
      <DisclaimerBanner />
      <main className="flex-grow container mx-auto px-4 py-8">
        {children}
      </main>
      <Footer />
    </div>
  );
};

export default Layout;
```

### Disclaimer Components

#### src/components/Disclaimer/DisclaimerBanner.tsx

```typescript
import React from 'react';
import { FaExclamationTriangle } from 'react-icons/fa';

const DisclaimerBanner: React.FC = () => {
  return (
    <div className="bg-yellow-50 border-l-4 border-yellow-400 p-4">
      <div className="container mx-auto flex items-start">
        <FaExclamationTriangle className="text-yellow-600 text-xl mr-3 mt-1 flex-shrink-0" />
        <div className="text-sm">
          <p className="font-semibold text-yellow-800 mb-1">
            For Educational Purposes Only
          </p>
          <p className="text-yellow-700">
            This tool provides general information about common medicines. Always consult a
            healthcare professional before taking any medication. If symptoms persist or worsen,
            seek immediate medical attention.
          </p>
        </div>
      </div>
    </div>
  );
};

export default DisclaimerBanner;
```

### Common Components

#### src/components/Common/Button.tsx

```typescript
import React from 'react';
import clsx from 'clsx';

interface ButtonProps {
  children: React.ReactNode;
  onClick?: () => void;
  variant?: 'primary' | 'secondary' | 'outline';
  size?: 'sm' | 'md' | 'lg';
  disabled?: boolean;
  type?: 'button' | 'submit' | 'reset';
  fullWidth?: boolean;
  className?: string;
}

const Button: React.FC<ButtonProps> = ({
  children,
  onClick,
  variant = 'primary',
  size = 'md',
  disabled = false,
  type = 'button',
  fullWidth = false,
  className,
}) => {
  const baseClasses = 'font-semibold rounded-lg transition-all duration-200 focus:outline-none focus:ring-2';
  
  const variantClasses = {
    primary: 'bg-blue-600 text-white hover:bg-blue-700 focus:ring-blue-500',
    secondary: 'bg-gray-600 text-white hover:bg-gray-700 focus:ring-gray-500',
    outline: 'bg-white border-2 border-blue-600 text-blue-600 hover:bg-blue-50 focus:ring-blue-500',
  };
  
  const sizeClasses = {
    sm: 'px-3 py-1.5 text-sm',
    md: 'px-4 py-2 text-base',
    lg: 'px-6 py-3 text-lg',
  };
  
  const disabledClasses = disabled
    ? 'opacity-50 cursor-not-allowed'
    : 'cursor-pointer';
  
  const widthClass = fullWidth ? 'w-full' : '';

  return (
    <button
      type={type}
      onClick={onClick}
      disabled={disabled}
      className={clsx(
        baseClasses,
        variantClasses[variant],
        sizeClasses[size],
        disabledClasses,
        widthClass,
        className
      )}
    >
      {children}
    </button>
  );
};

export default Button;
```

#### src/components/Common/Loading.tsx

```typescript
import React from 'react';

interface LoadingProps {
  message?: string;
}

const Loading: React.FC<LoadingProps> = ({ message = 'Loading...' }) => {
  return (
    <div className="flex flex-col items-center justify-center py-12">
      <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-blue-600"></div>
      <p className="mt-4 text-gray-600">{message}</p>
    </div>
  );
};

export default Loading;
```

#### src/components/Common/ErrorMessage.tsx

```typescript
import React from 'react';
import { FaExclamationCircle } from 'react-icons/fa';

interface ErrorMessageProps {
  message: string;
  onRetry?: () => void;
}

const ErrorMessage: React.FC<ErrorMessageProps> = ({ message, onRetry }) => {
  return (
    <div className="bg-red-50 border border-red-200 rounded-lg p-6 text-center">
      <FaExclamationCircle className="text-red-500 text-4xl mx-auto mb-3" />
      <h3 className="text-lg font-semibold text-red-800 mb-2">Something went wrong</h3>
      <p className="text-red-600 mb-4">{message}</p>
      {onRetry && (
        <button
          onClick={onRetry}
          className="bg-red-600 text-white px-4 py-2 rounded-lg hover:bg-red-700 transition"
        >
          Try Again
        </button>
      )}
    </div>
  );
};

export default ErrorMessage;
```

#### src/components/Common/Card.tsx

```typescript
import React from 'react';
import clsx from 'clsx';

interface CardProps {
  children: React.ReactNode;
  className?: string;
  onClick?: () => void;
  hoverable?: boolean;
}

const Card: React.FC<CardProps> = ({ children, className, onClick, hoverable = false }) => {
  return (
    <div
      onClick={onClick}
      className={clsx(
        'bg-white rounded-lg shadow-md p-6',
        hoverable && 'hover:shadow-lg transition-shadow cursor-pointer',
        className
      )}
    >
      {children}
    </div>
  );
};

export default Card;
```

### Symptom Components

#### src/components/SymptomSelector/SymptomCard.tsx

```typescript
import React from 'react';
import { FaChevronRight, FaCheckCircle } from 'react-icons/fa';
import { Symptom } from '@/types';
import Card from '../Common/Card';

interface SymptomCardProps {
  symptom: Symptom;
  onClick: (symptom: Symptom) => void;
}

const SymptomCard: React.FC<SymptomCardProps> = ({ symptom, onClick }) => {
  return (
    <Card hoverable onClick={() => onClick(symptom)}>
      <div className="flex items-center justify-between">
        <div className="flex-1">
          <h3 className="text-lg font-semibold text-gray-800 mb-1">
            {symptom.name}
          </h3>
          {symptom.description && (
            <p className="text-sm text-gray-600">{symptom.description}</p>
          )}
          <div className="mt-2 flex items-center space-x-2 text-xs text-gray-500">
            {symptom.is_terminal && (
              <span className="flex items-center">
                <FaCheckCircle className="mr-1 text-green-500" />
                Can select
              </span>
            )}
            {symptom.has_children && (
              <span className="text-blue-600">Has sub-options</span>
            )}
          </div>
        </div>
        <FaChevronRight className="text-gray-400 text-xl ml-4" />
      </div>
    </Card>
  );
};

export default SymptomCard;
```

#### src/components/SymptomSelector/SymptomList.tsx

```typescript
import React from 'react';
import { Symptom } from '@/types';
import SymptomCard from './SymptomCard';
import Loading from '../Common/Loading';
import ErrorMessage from '../Common/ErrorMessage';

interface SymptomListProps {
  symptoms: Symptom[];
  loading: boolean;
  error: string | null;
  onSymptomClick: (symptom: Symptom) => void;
  onRetry?: () => void;
}

const SymptomList: React.FC<SymptomListProps> = ({
  symptoms,
  loading,
  error,
  onSymptomClick,
  onRetry,
}) => {
  if (loading) {
    return <Loading message="Loading symptoms..." />;
  }

  if (error) {
    return <ErrorMessage message={error} onRetry={onRetry} />;
  }

  if (symptoms.length === 0) {
    return (
      <div className="text-center py-12">
        <p className="text-gray-500">No symptoms found</p>
      </div>
    );
  }

  return (
    <div className="grid gap-4 md:grid-cols-2 lg:grid-cols-3">
      {symptoms.map((symptom) => (
        <SymptomCard
          key={symptom.id}
          symptom={symptom}
          onClick={onSymptomClick}
        />
      ))}
    </div>
  );
};

export default SymptomList;
```

#### src/components/SymptomSelector/SymptomBreadcrumb.tsx

```typescript
import React from 'react';
import { FaHome, FaChevronRight } from 'react-icons/fa';
import { SymptomSelection } from '@/types';

interface SymptomBreadcrumbProps {
  selections: SymptomSelection[];
  onNavigate: (index: number) => void;
}

const SymptomBreadcrumb: React.FC<SymptomBreadcrumbProps> = ({ selections, onNavigate }) => {
  if (selections.length === 0) {
    return null;
  }

  return (
    <div className="bg-white rounded-lg shadow p-4 mb-6">
      <div className="flex items-center flex-wrap gap-2">
        <button
          onClick={() => onNavigate(-1)}
          className="text-blue-600 hover:text-blue-800 transition"
        >
          <FaHome className="text-lg" />
        </button>
        
        {selections.map((selection, index) => (
          <React.Fragment key={selection.id}>
            <FaChevronRight className="text-gray-400" />
            <button
              onClick={() => onNavigate(index)}
              className="text-blue-600 hover:text-blue-800 transition font-medium"
            >
              {selection.name}
            </button>
          </React.Fragment>
        ))}
      </div>
    </div>
  );
};

export default SymptomBreadcrumb;
```

### Medicine Components

#### src/components/MedicineSuggestion/MedicineCard.tsx

```typescript
import React from 'react';
import { FaPills, FaExclamationTriangle } from 'react-icons/fa';
import { MedicineSuggestion } from '@/types';
import Card from '../Common/Card';

interface MedicineCardProps {
  medicine: MedicineSuggestion;
  rank: number;
}

const MedicineCard: React.FC<MedicineCardProps> = ({ medicine, rank }) => {
  const confidenceColor = 
    medicine.confidence_score >= 80 ? 'text-green-600' :
    medicine.confidence_score >= 60 ? 'text-yellow-600' :
    'text-orange-600';

  return (
    <Card className="border-l-4 border-blue-500">
      <div className="flex items-start justify-between mb-3">
        <div className="flex items-center">
          <div className="bg-blue-100 p-3 rounded-full mr-4">
            <FaPills className="text-blue-600 text-2xl" />
          </div>
          <div>
            <div className="flex items-center space-x-2">
              <span className="bg-blue-600 text-white text-xs font-bold px-2 py-1 rounded">
                #{rank}
              </span>
              <h3 className="text-xl font-bold text-gray-800">
                {medicine.name}
              </h3>
            </div>
            {medicine.generic_name && (
              <p className="text-sm text-gray-500 mt-1">
                Generic: {medicine.generic_name}
              </p>
            )}
          </div>
        </div>
        <div className="text-right">
          <div className={`text-2xl font-bold ${confidenceColor}`}>
            {medicine.confidence_score}%
          </div>
          <div className="text-xs text-gray-500">Confidence</div>
        </div>
      </div>

      <div className="space-y-3">
        <div>
          <p className="text-sm font-semibold text-gray-700 mb-1">Category:</p>
          <span className="inline-block bg-gray-100 px-3 py-1 rounded-full text-sm text-gray-700">
            {medicine.category}
          </span>
        </div>

        {medicine.description && (
          <div>
            <p className="text-sm font-semibold text-gray-700 mb-1">Description:</p>
            <p className="text-sm text-gray-600">{medicine.description}</p>
          </div>
        )}

        {medicine.dosage_info && (
          <div>
            <p className="text-sm font-semibold text-gray-700 mb-1">Dosage:</p>
            <p className="text-sm text-gray-600">{medicine.dosage_info}</p>
          </div>
        )}

        {medicine.usage_instructions && (
          <div>
            <p className="text-sm font-semibold text-gray-700 mb-1">How to Use:</p>
            <p className="text-sm text-gray-600">{medicine.usage_instructions}</p>
          </div>
        )}

        {medicine.warnings && (
          <div className="bg-yellow-50 border-l-4 border-yellow-400 p-3 rounded">
            <div className="flex items-start">
              <FaExclamationTriangle className="text-yellow-600 mr-2 mt-1 flex-shrink-0" />
              <div>
                <p className="text-sm font-semibold text-yellow-800 mb-1">Warnings:</p>
                <p className="text-sm text-yellow-700">{medicine.warnings}</p>
              </div>
            </div>
          </div>
        )}

        {medicine.reason && (
          <div className="bg-blue-50 p-3 rounded">
            <p className="text-sm font-semibold text-blue-800 mb-1">Why suggested:</p>
            <p className="text-sm text-blue-700">{medicine.reason}</p>
          </div>
        )}
      </div>
    </Card>
  );
};

export default MedicineCard;
```

#### src/components/MedicineSuggestion/AdviceSection.tsx

```typescript
import React from 'react';
import { FaLightbulb, FaExclamationCircle } from 'react-icons/fa';
import Card from '../Common/Card';

interface AdviceSectionProps {
  advice: string[];
  warning: string;
}

const AdviceSection: React.FC<AdviceSectionProps> = ({ advice, warning }) => {
  return (
    <div className="space-y-4">
      {/* General Advice */}
      <Card className="bg-green-50 border-l-4 border-green-500">
        <div className="flex items-start">
          <FaLightbulb className="text-green-600 text-2xl mr-3 mt-1 flex-shrink-0" />
          <div className="flex-1">
            <h3 className="text-lg font-semibold text-green-800 mb-3">
              Health Advice
            </h3>
            <ul className="space-y-2">
              {advice.map((item, index) => (
                <li key={index} className="flex items-start">
                  <span className="text-green-600 mr-2">•</span>
                  <span className="text-sm text-green-700">{item}</span>
                </li>
              ))}
            </ul>
          </div>
        </div>
      </Card>

      {/* Warning */}
      <Card className="bg-red-50 border-l-4 border-red-500">
        <div className="flex items-start">
          <FaExclamationCircle className="text-red-600 text-2xl mr-3 mt-1 flex-shrink-0" />
          <div className="flex-1">
            <h3 className="text-lg font-semibold text-red-800 mb-2">
              Important Notice
            </h3>
            <p className="text-sm text-red-700">{warning}</p>
          </div>
        </div>
      </Card>
    </div>
  );
};

export default AdviceSection;
```

---

## Pages

### src/pages/HomePage.tsx

```typescript
import React from 'react';
import { useNavigate } from 'react-router-dom';
import { FaStethoscope, FaPills, FaShieldAlt } from 'react-icons/fa';
import Button from '@/components/Common/Button';
import Card from '@/components/Common/Card';

const HomePage: React.FC = () => {
  const navigate = useNavigate();

  return (
    <div className="max-w-4xl mx-auto">
      {/* Hero Section */}
      <div className="text-center mb-12">
        <h1 className="text-4xl md:text-5xl font-bold text-gray-900 mb-4">
          Welcome to Smart Healthcare Assistant
        </h1>
        <p className="text-xl text-gray-600 mb-8">
          Get informed about common medicines for your symptoms through our guided symptom checker
        </p>
        <Button
          size="lg"
          onClick={() => navigate('/symptoms')}
        >
          Start Symptom Check
        </Button>
      </div>

      {/* Features */}
      <div className="grid md:grid-cols-3 gap-6 mb-12">
        <Card>
          <div className="text-center">
            <div className="bg-blue-100 w-16 h-16 rounded-full flex items-center justify-center mx-auto mb-4">
              <FaStethoscope className="text-blue-600 text-3xl" />
            </div>
            <h3 className="text-lg font-semibold mb-2">Symptom-Based</h3>
            <p className="text-sm text-gray-600">
              Select your symptoms step by step through our guided process
            </p>
          </div>
        </Card>

        <Card>
          <div className="text-center">
            <div className="bg-green-100 w-16 h-16 rounded-full flex items-center justify-center mx-auto mb-4">
              <FaPills className="text-green-600 text-3xl" />
            </div>
            <h3 className="text-lg font-semibold mb-2">Common Medicines</h3>
            <p className="text-sm text-gray-600">
              Learn about commonly used over-the-counter medicines
            </p>
          </div>
        </Card>

        <Card>
          <div className="text-center">
            <div className="bg-purple-100 w-16 h-16 rounded-full flex items-center justify-center mx-auto mb-4">
              <FaShieldAlt className="text-purple-600 text-3xl" />
            </div>
            <h3 className="text-lg font-semibold mb-2">Educational</h3>
            <p className="text-sm text-gray-600">
              For information purposes - always consult a doctor
            </p>
          </div>
        </Card>
      </div>

      {/* How it Works */}
      <Card className="bg-gray-50">
        <h2 className="text-2xl font-bold text-gray-900 mb-4">How It Works</h2>
        <ol className="space-y-3">
          <li className="flex items-start">
            <span className="bg-blue-600 text-white w-8 h-8 rounded-full flex items-center justify-center mr-3 flex-shrink-0 font-bold">
              1
            </span>
            <div>
              <h4 className="font-semibold">Select Your Primary Symptom</h4>
              <p className="text-sm text-gray-600">Choose from a list of common symptoms</p>
            </div>
          </li>
          <li className="flex items-start">
            <span className="bg-blue-600 text-white w-8 h-8 rounded-full flex items-center justify-center mr-3 flex-shrink-0 font-bold">
              2
            </span>
            <div>
              <h4 className="font-semibold">Refine with Additional Details</h4>
              <p className="text-sm text-gray-600">Answer follow-up questions about your symptoms</p>
            </div>
          </li>
          <li className="flex items-start">
            <span className="bg-blue-600 text-white w-8 h-8 rounded-full flex items-center justify-center mr-3 flex-shrink-0 font-bold">
              3
            </span>
            <div>
              <h4 className="font-semibold">Get Medicine Suggestions</h4>
              <p className="text-sm text-gray-600">View commonly used medicines with dosage information</p>
            </div>
          </li>
          <li className="flex items-start">
            <span className="bg-blue-600 text-white w-8 h-8 rounded-full flex items-center justify-center mr-3 flex-shrink-0 font-bold">
              4
            </span>
            <div>
              <h4 className="font-semibold">Consult a Healthcare Professional</h4>
              <p className="text-sm text-gray-600">Use this information to have an informed conversation with your doctor</p>
            </div>
          </li>
        </ol>
      </Card>
    </div>
  );
};

export default HomePage;
```

### src/pages/SymptomFlow.tsx

```typescript
import React, { useState, useEffect } from 'react';
import { useNavigate } from 'react-router-dom';
import { Symptom, SymptomSelection } from '@/types';
import { symptomService } from '@/services/symptomService';
import SymptomList from '@/components/SymptomSelector/SymptomList';
import SymptomBreadcrumb from '@/components/SymptomSelector/SymptomBreadcrumb';
import Button from '@/components/Common/Button';

const SymptomFlow: React.FC = () => {
  const navigate = useNavigate();
  const [symptoms, setSymptoms] = useState<Symptom[]>([]);
  const [selections, setSelections] = useState<SymptomSelection[]>([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  // Load initial symptoms or children based on current selection
  useEffect(() => {
    loadSymptoms();
  }, [selections]);

  const loadSymptoms = async () => {
    setLoading(true);
    setError(null);

    try {
      let data: Symptom[];
      
      if (selections.length === 0) {
        // Load root symptoms
        data = await symptomService.getRootSymptoms();
      } else {
        // Load children of last selection
        const lastSelection = selections[selections.length - 1];
        data = await symptomService.getChildSymptoms(lastSelection.id);
      }

      setSymptoms(data);
    } catch (err: any) {
      setError(err.response?.data?.detail || 'Failed to load symptoms');
    } finally {
      setLoading(false);
    }
  };

  const handleSymptomClick = (symptom: Symptom) => {
    // Add to selections
    const newSelection: SymptomSelection = {
      id: symptom.id,
      name: symptom.name,
      level: symptom.level,
    };

    setSelections([...selections, newSelection]);

    // If no children, this is terminal - proceed to results
    if (!symptom.has_children || symptom.is_terminal) {
      // Give user option to get suggestions
      setTimeout(() => {
        const proceed = window.confirm(
          `You selected: ${symptom.name}\n\nWould you like to get medicine suggestions?`
        );
        if (proceed) {
          handleGetSuggestions();
        }
      }, 100);
    }
  };

  const handleNavigate = (index: number) => {
    if (index === -1) {
      // Go to home
      setSelections([]);
    } else {
      // Go to specific level
      setSelections(selections.slice(0, index + 1));
    }
  };

  const handleGetSuggestions = () => {
    // Navigate to results with selected symptom IDs
    const symptomIds = selections.map(s => s.id);
    navigate('/results', { state: { symptomIds } });
  };

  const canGetSuggestions = selections.length > 0;

  return (
    <div className="max-w-6xl mx-auto">
      <div className="mb-6">
        <h1 className="text-3xl font-bold text-gray-900 mb-2">
          {selections.length === 0 ? 'Select Your Symptom' : 'Refine Your Selection'}
        </h1>
        <p className="text-gray-600">
          {selections.length === 0
            ? 'Choose the symptom that best describes what you\'re experiencing'
            : 'Select additional details about your symptom'}
        </p>
      </div>

      <SymptomBreadcrumb selections={selections} onNavigate={handleNavigate} />

      <div className="mb-6">
        <SymptomList
          symptoms={symptoms}
          loading={loading}
          error={error}
          onSymptomClick={handleSymptomClick}
          onRetry={loadSymptoms}
        />
      </div>

      {canGetSuggestions && symptoms.length === 0 && !loading && (
        <div className="text-center py-8">
          <p className="text-gray-600 mb-4">
            No more refinement options available.
          </p>
          <Button size="lg" onClick={handleGetSuggestions}>
            Get Medicine Suggestions
          </Button>
        </div>
      )}
    </div>
  );
};

export default SymptomFlow;
```

### src/pages/ResultsPage.tsx

```typescript
import React, { useState, useEffect } from 'react';
import { useLocation, useNavigate } from 'react-router-dom';
import { SuggestionResponse } from '@/types';
import { symptomService } from '@/services/symptomService';
import MedicineCard from '@/components/MedicineSuggestion/MedicineCard';
import AdviceSection from '@/components/MedicineSuggestion/AdviceSection';
import Button from '@/components/Common/Button';
import Loading from '@/components/Common/Loading';
import ErrorMessage from '@/components/Common/ErrorMessage';
import Card from '@/components/Common/Card';

const ResultsPage: React.FC = () => {
  const location = useLocation();
  const navigate = useNavigate();
  const [results, setResults] = useState<SuggestionResponse | null>(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  const symptomIds = location.state?.symptomIds as number[] | undefined;

  useEffect(() => {
    if (!symptomIds || symptomIds.length === 0) {
      navigate('/symptoms');
      return;
    }

    loadSuggestions();
  }, [symptomIds]);

  const loadSuggestions = async () => {
    if (!symptomIds) return;

    setLoading(true);
    setError(null);

    try {
      const data = await symptomService.evaluateSymptoms(symptomIds);
      setResults(data);
    } catch (err: any) {
      setError(err.response?.data?.detail || 'Failed to get suggestions');
    } finally {
      setLoading(false);
    }
  };

  const handleNewSearch = () => {
    navigate('/symptoms');
  };

  if (loading) {
    return <Loading message="Analyzing your symptoms..." />;
  }

  if (error) {
    return (
      <div className="max-w-4xl mx-auto">
        <ErrorMessage message={error} onRetry={loadSuggestions} />
        <div className="mt-4 text-center">
          <Button onClick={handleNewSearch}>Start New Search</Button>
        </div>
      </div>
    );
  }

  if (!results) {
    return null;
  }

  return (
    <div className="max-w-4xl mx-auto">
      {/* Header */}
      <div className="mb-8">
        <div className="flex items-center justify-between mb-4">
          <h1 className="text-3xl font-bold text-gray-900">
            Suggested Medicines
          </h1>
          <Button variant="outline" onClick={handleNewSearch}>
            New Search
          </Button>
        </div>

        <Card className="bg-blue-50 border-l-4 border-blue-500">
          <div>
            <h2 className="text-xl font-semibold text-blue-900 mb-2">
              Condition: {results.condition}
            </h2>
            {results.description && (
              <p className="text-blue-700 mb-3">{results.description}</p>
            )}
            <div className="flex items-center space-x-4 text-sm">
              <span className="text-blue-700">
                <strong>Confidence:</strong> {results.confidence.toFixed(1)}%
              </span>
              <span className="text-blue-700">
                <strong>Suggestions:</strong> {results.suggestions.length}
              </span>
            </div>
          </div>
        </Card>
      </div>

      {/* Medicines */}
      <div className="mb-8">
        <h2 className="text-2xl font-bold text-gray-900 mb-4">
          Recommended Medicines
        </h2>
        <div className="space-y-6">
          {results.suggestions.map((medicine, index) => (
            <MedicineCard
              key={medicine.id}
              medicine={medicine}
              rank={index + 1}
            />
          ))}
        </div>
      </div>

      {/* Advice */}
      <AdviceSection advice={results.advice} warning={results.warning} />

      {/* Action Buttons */}
      <div className="mt-8 text-center space-x-4">
        <Button onClick={() => window.print()}>
          Print Results
        </Button>
        <Button variant="outline" onClick={handleNewSearch}>
          Start New Search
        </Button>
      </div>
    </div>
  );
};

export default ResultsPage;
```

---

## Styling (Tailwind CSS)

### tailwind.config.js

```javascript
/** @type {import('tailwindcss').Config} */
module.exports = {
  content: [
    "./src/**/*.{js,jsx,ts,tsx}",
  ],
  theme: {
    extend: {
      colors: {
        primary: {
          50: '#eff6ff',
          100: '#dbeafe',
          200: '#bfdbfe',
          300: '#93c5fd',
          400: '#60a5fa',
          500: '#3b82f6',
          600: '#2563eb',
          700: '#1d4ed8',
          800: '#1e40af',
          900: '#1e3a8a',
        },
      },
    },
  },
  plugins: [],
}
```

### src/styles/index.css

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

/* Custom styles */
body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', 'Oxygen',
    'Ubuntu', 'Cantarell', 'Fira Sans', 'Droid Sans', 'Helvetica Neue',
    sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Print styles */
@media print {
  header, footer, button {
    display: none !important;
  }
  
  .no-print {
    display: none !important;
  }
}

/* Animations */
@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.fade-in {
  animation: fadeIn 0.3s ease-in-out;
}
```

---

## Main App Files

### src/App.tsx

```typescript
import React from 'react';
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import Layout from './components/Layout/Layout';
import HomePage from './pages/HomePage';
import SymptomFlow from './pages/SymptomFlow';
import ResultsPage from './pages/ResultsPage';

function App() {
  return (
    <BrowserRouter>
      <Layout>
        <Routes>
          <Route path="/" element={<HomePage />} />
          <Route path="/symptoms" element={<SymptomFlow />} />
          <Route path="/results" element={<ResultsPage />} />
          <Route path="*" element={<div className="text-center py-12"><h1 className="text-2xl font-bold">404 - Page Not Found</h1></div>} />
        </Routes>
      </Layout>
    </BrowserRouter>
  );
}

export default App;
```

### src/index.tsx

```typescript
import React from 'react';
import ReactDOM from 'react-dom/client';
import './styles/index.css';
import App from './App';

const root = ReactDOM.createRoot(
  document.getElementById('root') as HTMLElement
);

root.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

---

## Testing

### Example Test

```typescript
import { render, screen } from '@testing-library/react';
import Button from './components/Common/Button';

test('renders button with text', () => {
  render(<Button>Click Me</Button>);
  const buttonElement = screen.getByText(/click me/i);
  expect(buttonElement).toBeInTheDocument();
});
```

---

## Running the Application

```bash
# Install dependencies
npm install

# Start development server
npm start

# Build for production
npm run build

# Run tests
npm test
```

---

## Responsive Design Tips

1. Use Tailwind's responsive prefixes: `md:` `lg:` `xl:`
2. Test on multiple screen sizes
3. Ensure touch-friendly tap targets (min 44x44px)
4. Use flexible layouts with flexbox/grid
5. Optimize images for mobile

---