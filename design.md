# Design Document: Agri-Intelligence Bot

## Overview

The Agri-Intelligence Bot is a mobile-first agricultural intelligence platform designed for a 48-hour hackathon MVP. The system architecture follows a clean separation between the React Native mobile frontend, Python FastAPI backend, and dual database strategy (PostgreSQL for structured data, Firebase for real-time sensor streams).

### Core Design Principles

1. **Offline-First**: Mobile app functions with cached data when connectivity is unavailable
2. **Voice-First UX**: Primary interaction through voice in local languages, with visual fallbacks
3. **Fast AI Inference**: <5 second pest detection, <8 second voice query responses
4. **Graceful Degradation**: System adapts alert delivery based on connectivity (push → SMS)
5. **Low-Literacy Design**: Icon-driven UI with minimal text dependency

### Technology Stack

- **Frontend**: React Native (iOS/Android), AsyncStorage for offline caching
- **Backend**: Python FastAPI with async/await for concurrent request handling
- **AI Models**: 
  - Whisper (OpenAI) for speech-to-text
  - IndicTrans2 for multilingual translation
  - TensorFlow/PyTorch CNN for pest detection (MobileNetV3 backbone)
- **Databases**: 
  - PostgreSQL for farmer profiles, crop history, pest diagnoses
  - Firebase Realtime Database for IoT sensor streams
- **External Services**: 
  - Twilio for SMS alerts
  - Firebase Cloud Messaging (FCM) for push notifications

## Architecture

### System Architecture Diagram

```mermaid
graph TB
    subgraph "Mobile App (React Native)"
        UI[UI Layer]
        Cache[AsyncStorage Cache]
        Queue[Upload Queue]
    end
    
    subgraph "Backend (FastAPI)"
        API[API Gateway]
        Auth[Auth Middleware]
        VoiceService[Voice Service]
        PestService[Pest Detection Service]
        AlertService[Alert Service]
        SensorService[Sensor Service]
    end
    
    subgraph "AI Models"
        Whisper[Whisper STT]
        IndicTrans[IndicTrans2]
        PestModel[Pest CNN Model]
    end
    
    subgraph "Data Layer"
        Postgres[(PostgreSQL)]
        Firebase[(Firebase)]
    end
    
    subgraph "External Services"
        FCM[Firebase Cloud Messaging]
        Twilio[Twilio SMS]
    end
    
    UI --> Cache
    UI --> Queue
    UI --> API
    API --> Auth
    Auth --> VoiceService
    Auth --> PestService
    Auth --> AlertService
    Auth --> SensorService
    
    VoiceService --> Whisper
    VoiceService --> IndicTrans
    PestService --> PestModel
    
    VoiceService --> Postgres
    PestService --> Postgres
    SensorService --> Firebase
    AlertService --> FCM
    AlertService --> Twilio
    
    SensorService --> Postgres
```

### Request Flow Examples

**Voice Query Flow:**
1. Farmer presses voice button → Mobile app records audio
2. Audio sent to `/voice-query` endpoint
3. Whisper converts audio to text (Hindi/Telugu/etc.)
4. IndicTrans2 translates to English
5. LLM generates farming advice response
6. IndicTrans2 translates response back to local language
7. Text-to-speech converts to audio
8. Audio response returned to mobile app

**Pest Detection Flow:**
1. Farmer captures crop image → Mobile app uploads to `/upload-pest-image`
2. Image preprocessed (resize to 224x224, normalize)
3. CNN model predicts pest/disease class + confidence
4. If confidence >70%, fetch remedy from database
5. Translate remedy to local language
6. Return diagnosis + remedies to mobile app
7. Store diagnosis in PostgreSQL for farmer's history

**Irrigation Alert Flow:**
1. IoT sensor pushes moisture reading to Firebase
2. Backend sensor service listens to Firebase stream
3. When moisture <20%, trigger alert
4. Alert service checks farmer's connectivity status
5. If online: Send FCM push notification
6. If offline: Send Twilio SMS
7. Log alert delivery status in PostgreSQL

## Components and Interfaces

### Mobile App Components

#### 1. Dashboard Screen
- **Responsibility**: Main entry point with 4 large icon buttons
- **UI Elements**:
  - Voice Query button (microphone icon)
  - Pest Upload button (camera icon)
  - Field Data button (sensor icon)
  - Profile button (user icon)
- **State Management**: React Context for user profile, language preference
- **Offline Behavior**: Display cached field data with staleness indicator

#### 2. Voice Query Component
- **Responsibility**: Record audio, send to backend, play response
- **Dependencies**: `react-native-audio-recorder-player`
- **Interface**:
  ```typescript
  interface VoiceQueryProps {
    language: string;
    onQueryComplete: (response: AudioResponse) => void;
  }
  
  interface AudioResponse {
    transcription: string;
    responseText: string;
    responseAudio: string; // base64 encoded audio
  }
  ```

#### 3. Pest Upload Component
- **Responsibility**: Capture/select image, upload, display diagnosis
- **Dependencies**: `react-native-image-picker`
- **Interface**:
  ```typescript
  interface PestUploadProps {
    farmerId: string;
    fieldId: string;
    onDiagnosisReceived: (diagnosis: PestDiagnosis) => void;
  }
  
  interface PestDiagnosis {
    pestName: string;
    confidence: number;
    organicRemedy: string;
    chemicalRemedy: string;
    imageUrl: string;
  }
  ```

#### 4. Field Data Component
- **Responsibility**: Display real-time sensor readings with visual indicators
- **Interface**:
  ```typescript
  interface FieldDataProps {
    fieldId: string;
  }
  
  interface SensorReading {
    moisture: number;
    temperature: number;
    timestamp: Date;
    isStale: boolean; // true if >1 hour old
  }
  ```

#### 5. Offline Queue Manager
- **Responsibility**: Queue uploads when offline, sync when online
- **Storage**: AsyncStorage
- **Interface**:
  ```typescript
  interface QueueManager {
    enqueue(item: QueueItem): Promise<void>;
    processQueue(): Promise<void>;
    getQueueSize(): number;
  }
  
  interface QueueItem {
    type: 'pest_image' | 'voice_query';
    data: any;
    timestamp: Date;
  }
  ```

### Backend API Components

#### 1. API Gateway (`main.py`)
- **Responsibility**: Route requests, apply middleware, handle CORS
- **Framework**: FastAPI with Uvicorn
- **Middleware Stack**:
  - CORS middleware (allow mobile app origins)
  - JWT authentication middleware
  - Rate limiting middleware (100 req/min per user)
  - Request logging middleware

#### 2. Authentication Service (`auth.py`)
- **Responsibility**: JWT token generation, validation, refresh
- **Interface**:
  ```python
  class AuthService:
      def create_token(self, farmer_id: str) -> str:
          """Generate JWT token with 24h expiry"""
          
      def verify_token(self, token: str) -> dict:
          """Validate token and return farmer_id"""
          
      def register_farmer(self, profile: FarmerProfile) -> str:
          """Create new farmer account, return farmer_id"""
  ```

#### 3. Voice Service (`voice_service.py`)
- **Responsibility**: Speech-to-text, translation, response generation
- **Dependencies**: Whisper, IndicTrans2, OpenAI API (for response generation)
- **Interface**:
  ```python
  class VoiceService:
      def process_voice_query(
          self, 
          audio_bytes: bytes, 
          language: str
      ) -> VoiceResponse:
          """
          1. Whisper: audio → text (local language)
          2. IndicTrans2: local language → English
          3. LLM: generate farming advice
          4. IndicTrans2: English → local language
          5. TTS: text → audio
          """
          
  @dataclass
  class VoiceResponse:
      transcription: str
      response_text: str
      response_audio: bytes
      processing_time: float
  ```

#### 4. Pest Detection Service (`pest_service.py`)
- **Responsibility**: Image preprocessing, CNN inference, remedy lookup
- **Model**: MobileNetV3 fine-tuned on Indian crop disease dataset
- **Interface**:
  ```python
  class PestDetectionService:
      def __init__(self):
          self.model = load_model('pest_model.h5')
          self.class_labels = load_labels('pest_classes.json')
          
      def detect_pest(
          self, 
          image_bytes: bytes
      ) -> PestDetection:
          """
          1. Preprocess image (resize, normalize)
          2. Run CNN inference
          3. Get top prediction + confidence
          4. If confidence >70%, fetch remedies
          """
          
  @dataclass
  class PestDetection:
      pest_name: str
      confidence: float
      organic_remedy: str
      chemical_remedy: str
      requires_more_images: bool
  ```

#### 5. Alert Service (`alert_service.py`)
- **Responsibility**: Multi-channel alert delivery with fallback logic
- **Dependencies**: Firebase Admin SDK (FCM), Twilio SDK
- **Interface**:
  ```python
  class AlertService:
      def send_alert(
          self, 
          farmer_id: str, 
          message: str, 
          alert_type: AlertType
      ) -> AlertResult:
          """
          1. Check farmer's connectivity status
          2. If online: send FCM push
          3. If offline: send Twilio SMS
          4. Log delivery status
          5. Return result
          """
          
  class AlertType(Enum):
      IRRIGATION = "irrigation"
      PEST_DETECTED = "pest_detected"
      WEATHER = "weather"
      
  @dataclass
  class AlertResult:
      success: bool
      channel: str  # 'fcm' or 'sms'
      delivery_time: datetime
  ```

#### 6. Sensor Service (`sensor_service.py`)
- **Responsibility**: Listen to Firebase sensor stream, trigger irrigation alerts
- **Dependencies**: Firebase Admin SDK
- **Interface**:
  ```python
  class SensorService:
      def __init__(self):
          self.firebase_db = firebase_admin.db
          self.alert_service = AlertService()
          
      def listen_to_sensors(self):
          """
          Background task that listens to Firebase
          sensor data stream and triggers alerts
          """
          
      def process_sensor_reading(
          self, 
          field_id: str, 
          reading: SensorReading
      ):
          """
          1. Store reading in Firebase
          2. Check moisture threshold
          3. If <20%, trigger irrigation alert
          4. If >25% after alert, send confirmation
          """
          
  @dataclass
  class SensorReading:
      field_id: str
      moisture: float
      temperature: float
      timestamp: datetime
  ```

### Database Schemas

#### PostgreSQL Schema

```sql
-- Farmer profiles
CREATE TABLE farmers (
    farmer_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    phone VARCHAR(15) UNIQUE NOT NULL,
    language VARCHAR(10) DEFAULT 'hi',
    location POINT,
    farm_size_acres DECIMAL(10,2),
    created_at TIMESTAMP DEFAULT NOW()
);

-- Fields (farmers can have multiple fields)
CREATE TABLE fields (
    field_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    farmer_id UUID REFERENCES farmers(farmer_id),
    field_name VARCHAR(255),
    crop_type VARCHAR(100),
    planting_date DATE,
    location POINT,
    created_at TIMESTAMP DEFAULT NOW()
);

-- Pest diagnoses history
CREATE TABLE pest_diagnoses (
    diagnosis_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    farmer_id UUID REFERENCES farmers(farmer_id),
    field_id UUID REFERENCES fields(field_id),
    pest_name VARCHAR(255),
    confidence DECIMAL(5,2),
    image_url TEXT,
    organic_remedy TEXT,
    chemical_remedy TEXT,
    diagnosed_at TIMESTAMP DEFAULT NOW()
);

-- Alert delivery logs
CREATE TABLE alert_logs (
    alert_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    farmer_id UUID REFERENCES farmers(farmer_id),
    alert_type VARCHAR(50),
    message TEXT,
    channel VARCHAR(10), -- 'fcm' or 'sms'
    delivery_status VARCHAR(20),
    sent_at TIMESTAMP DEFAULT NOW()
);

-- Indexes for performance
CREATE INDEX idx_farmer_phone ON farmers(phone);
CREATE INDEX idx_field_farmer ON fields(farmer_id);
CREATE INDEX idx_diagnosis_farmer ON pest_diagnoses(farmer_id);
CREATE INDEX idx_alert_farmer ON alert_logs(farmer_id);
```

#### Firebase Schema

```json
{
  "sensor_data": {
    "{field_id}": {
      "latest": {
        "moisture": 18.5,
        "temperature": 28.3,
        "timestamp": 1704067200000
      },
      "history": {
        "{timestamp}": {
          "moisture": 18.5,
          "temperature": 28.3
        }
      }
    }
  },
  "connectivity_status": {
    "{farmer_id}": {
      "is_online": true,
      "last_seen": 1704067200000,
      "fcm_token": "fcm_device_token_here"
    }
  }
}
```

## Data Models

### Core Domain Models

```python
from dataclasses import dataclass
from datetime import datetime
from enum import Enum
from typing import Optional, List

@dataclass
class FarmerProfile:
    farmer_id: str
    name: str
    phone: str
    language: str  # 'hi', 'te', 'mr', 'ta', 'kn'
    location: tuple[float, float]  # (lat, lon)
    farm_size_acres: float
    created_at: datetime

@dataclass
class Field:
    field_id: str
    farmer_id: str
    field_name: str
    crop_type: str
    planting_date: datetime
    location: tuple[float, float]

@dataclass
class PestDiagnosis:
    diagnosis_id: str
    farmer_id: str
    field_id: str
    pest_name: str
    confidence: float
    image_url: str
    organic_remedy: str
    chemical_remedy: str
    diagnosed_at: datetime

@dataclass
class SensorReading:
    field_id: str
    moisture: float  # percentage
    temperature: float  # celsius
    timestamp: datetime
    is_stale: bool  # true if >1 hour old

class AlertType(Enum):
    IRRIGATION = "irrigation"
    PEST_DETECTED = "pest_detected"
    SYSTEM = "system"

class AlertChannel(Enum):
    FCM = "fcm"
    SMS = "sms"

@dataclass
class Alert:
    alert_id: str
    farmer_id: str
    alert_type: AlertType
    message: str
    channel: AlertChannel
    delivery_status: str  # 'sent', 'failed', 'pending'
    sent_at: datetime
```

### API Request/Response Models

```python
from pydantic import BaseModel, Field
from typing import Optional

class VoiceQueryRequest(BaseModel):
    audio_base64: str = Field(..., description="Base64 encoded audio")
    language: str = Field(..., description="Language code: hi, te, mr, ta, kn")
    farmer_id: str

class VoiceQueryResponse(BaseModel):
    transcription: str
    response_text: str
    response_audio_base64: str
    processing_time_seconds: float

class PestImageUploadRequest(BaseModel):
    image_base64: str
    farmer_id: str
    field_id: str

class PestImageUploadResponse(BaseModel):
    diagnosis_id: str
    pest_name: str
    confidence: float
    organic_remedy: str
    chemical_remedy: str
    requires_more_images: bool

class FieldDataRequest(BaseModel):
    field_id: str
    farmer_id: str

class FieldDataResponse(BaseModel):
    moisture: float
    temperature: float
    timestamp: str
    is_stale: bool
    alert_triggered: bool
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

