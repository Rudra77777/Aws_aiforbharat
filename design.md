# CareFlow AI - Design Document
## Hackathon MVP Architecture

## System Overview

CareFlow AI is designed as a lightweight workflow automation system with n8n as the central orchestration engine. The architecture prioritizes rapid development and clear demonstration of AI-powered healthcare workflow automation within a 48-hour hackathon timeframe.

### Architecture Principles
- **n8n-First**: All business logic and workflows implemented in n8n
- **Minimal Custom Code**: React frontend and simple API layer only
- **Demo-Focused**: 2-3 synthetic patient scenarios for clear presentation
- **AI-Enhanced**: LLM integration for summarization and communication
- **Hackathon-Optimized**: Fast setup, local development, clear value demonstration

## System Architecture

```
┌─────────────────┐    ┌──────────────────┐    ┌─────────────────┐
│   React Frontend│    │   Simple API     │    │   n8n Workflows │
│   - Forms       │◄──►│   - Webhooks     │◄──►│   - Orchestration│
│   - Status      │    │   - Data Bridge  │    │   - AI Calls    │
│   - Previews    │    │   - Auth         │    │   - Scheduling  │
└─────────────────┘    └──────────────────┘    └─────────────────┘
                                │                        │
                                ▼                        ▼
                       ┌──────────────────┐    ┌─────────────────┐
                       │   SQLite DB      │    │   External APIs │
                       │   - Patients     │    │   - OpenAI      │
                       │   - Workflows    │    │   - Email/SMS   │
                       │   - Messages     │    │   - Calendar    │
                       └──────────────────┘    └─────────────────┘
```

## Component Design

### 1. React Frontend (Minimal UI)

**Purpose**: Simple interface for demo and interaction
**Technology**: React with basic styling (CSS/Tailwind)

#### Key Components:
```
src/
├── components/
│   ├── PatientDashboard.jsx     # Patient view for communications
│   ├── StaffDashboard.jsx       # Staff workflow management
│   ├── WorkflowStatus.jsx       # Real-time workflow progress
│   └── MessagePreview.jsx       # AI-generated message preview
├── pages/
│   ├── PatientView.jsx          # Patient interaction interface
│   └── StaffView.jsx            # Staff management interface
└── services/
    └── api.js                   # API communication layer
```

#### UI Features:
- **Patient Interface**: Simple forms for updates, message viewing
- **Staff Interface**: Workflow triggers, message approval, escalation handling
- **Status Dashboard**: Real-time workflow progress visualization
- **Message Preview**: AI-generated content before sending

### 2. Simple API Layer (Node.js/Express)

**Purpose**: Bridge between React frontend and n8n workflows
**Technology**: Node.js with Express (minimal setup)

#### API Endpoints:
```javascript
// Patient Management
POST /api/patients/enroll          # Enroll patient in workflow
GET  /api/patients/:id/status      # Get workflow status
POST /api/patients/:id/update      # Patient updates/responses

// Staff Operations
GET  /api/workflows/active         # Active workflows
POST /api/workflows/trigger        # Manual workflow triggers
POST /api/messages/approve         # Approve AI-generated messages

// n8n Integration
POST /api/webhooks/n8n/*          # n8n webhook endpoints
GET  /api/workflows/logs          # Workflow execution logs
```

### 3. n8n Workflow Engine (Core System)

**Purpose**: Primary business logic and orchestration
**Technology**: n8n with custom nodes and integrations

#### Core Workflows:

##### Workflow 1: Patient Enrollment & Navigation
```
Trigger: Patient Enrollment
├── Create Patient Record
├── Initialize Communication Schedule
├── Generate Welcome Message (AI)
├── Send Initial Communication
└── Schedule Follow-up Triggers
```

##### Workflow 2: Automated Follow-up Engine
```
Trigger: Scheduled Follow-up
├── Check Patient Response Status
├── Generate Personalized Message (AI)
├── Send Communication (Email/SMS)
├── Log Interaction
└── Schedule Next Follow-up OR Escalate
```

##### Workflow 3: Visit Summary Generation
```
Trigger: Visit Notes Input
├── Process Notes with AI
├── Generate Staff Summary
├── Generate Patient-Friendly Summary
├── Flag for Staff Approval
└── Queue for Patient Communication
```

##### Workflow 4: Reminder & Escalation System
```
Trigger: Reminder Schedule
├── Check Response History
├── Generate Reminder Message
├── Send Reminder
├── Track Response
└── Escalate if No Response (Configurable)
```

### 4. Data Layer (SQLite)

**Purpose**: Lightweight persistence for demo scenarios
**Technology**: SQLite with simple schema

#### Database Schema:
```sql
-- Patients table
CREATE TABLE patients (
    id INTEGER PRIMARY KEY,
    name TEXT NOT NULL,
    email TEXT,
    phone TEXT,
    enrollment_date DATETIME,
    workflow_status TEXT,
    preferences JSON
);

-- Workflows table
CREATE TABLE workflows (
    id INTEGER PRIMARY KEY,
    patient_id INTEGER,
    workflow_type TEXT,
    status TEXT,
    created_at DATETIME,
    updated_at DATETIME,
    metadata JSON,
    FOREIGN KEY (patient_id) REFERENCES patients(id)
);

-- Messages table
CREATE TABLE messages (
    id INTEGER PRIMARY KEY,
    patient_id INTEGER,
    workflow_id INTEGER,
    message_type TEXT,
    content TEXT,
    ai_generated BOOLEAN,
    approved BOOLEAN,
    sent_at DATETIME,
    response_received BOOLEAN,
    FOREIGN KEY (patient_id) REFERENCES patients(id),
    FOREIGN KEY (workflow_id) REFERENCES workflows(id)
);

-- Workflow logs table
CREATE TABLE workflow_logs (
    id INTEGER PRIMARY KEY,
    workflow_id INTEGER,
    step_name TEXT,
    status TEXT,
    timestamp DATETIME,
    details JSON,
    FOREIGN KEY (workflow_id) REFERENCES workflows(id)
);
```

## AI Integration Design

### LLM Integration Strategy
**Provider**: OpenAI API (configurable for other providers)
**Usage**: Summarization, communication generation, content classification

#### AI Functions:

##### 1. Visit Summary Generation
```javascript
// n8n AI Node Configuration
{
  "prompt": "Summarize the following visit notes for: 1) Staff review 2) Patient communication. Focus on key points, next steps, and important information. Notes: {{$json.visitNotes}}",
  "maxTokens": 500,
  "temperature": 0.3
}
```

##### 2. Follow-up Message Generation
```javascript
{
  "prompt": "Generate a friendly follow-up message for a patient based on their visit summary and current status. Keep it professional but warm. Summary: {{$json.summary}} Status: {{$json.status}}",
  "maxTokens": 200,
  "temperature": 0.5
}
```

##### 3. Response Classification
```javascript
{
  "prompt": "Classify this patient response as: 'positive', 'concern', 'question', or 'urgent'. Response: {{$json.patientResponse}}",
  "maxTokens": 50,
  "temperature": 0.1
}
```

## Demo Scenarios

### Scenario 1: Post-Visit Follow-up
**Patient**: Sarah Johnson (Routine Check-up)
**Workflow**: 
1. Visit notes entered → AI summary generated
2. 24-hour follow-up scheduled → Personalized message sent
3. Patient responds positively → Workflow completes
4. 1-week wellness check scheduled

### Scenario 2: Appointment Reminder with Escalation
**Patient**: Mike Chen (Specialist Appointment)
**Workflow**:
1. Appointment scheduled → Initial reminder (3 days prior)
2. No response → Second reminder (1 day prior)
3. Still no response → Staff escalation triggered
4. Staff intervention → Manual outreach

### Scenario 3: Multi-step Care Navigation
**Patient**: Emma Davis (Physical Therapy Series)
**Workflow**:
1. Initial PT session → Welcome workflow triggered
2. Progress check after session 3 → AI-generated check-in
3. Midpoint assessment → Summary and encouragement
4. Series completion → Final summary and next steps

## Technical Implementation Plan

### Phase 1: Foundation (Hours 1-8)
- [ ] Set up development environment
- [ ] Initialize React frontend with basic routing
- [ ] Set up n8n instance with basic workflows
- [ ] Create SQLite database with schema
- [ ] Implement basic API endpoints

### Phase 2: Core Workflows (Hours 9-24)
- [ ] Build patient enrollment workflow in n8n
- [ ] Implement follow-up automation workflow
- [ ] Create visit summary generation workflow
- [ ] Set up reminder and escalation workflow
- [ ] Integrate AI API calls in n8n

### Phase 3: Frontend Integration (Hours 25-36)
- [ ] Build patient dashboard interface
- [ ] Create staff management interface
- [ ] Implement workflow status visualization
- [ ] Add message preview and approval system
- [ ] Connect frontend to n8n webhooks

### Phase 4: Demo Preparation (Hours 37-48)
- [ ] Load synthetic patient data scenarios
- [ ] Test all workflow paths end-to-end
- [ ] Polish UI for presentation
- [ ] Prepare demo script and talking points
- [ ] Create presentation materials

## Deployment & Demo Setup

### Local Development Setup
```bash
# 1. Start n8n
npx n8n start

# 2. Start API server
cd api && npm start

# 3. Start React frontend
cd frontend && npm start

# 4. Initialize demo data
node scripts/setup-demo-data.js
```

### Docker Setup (Optional)
```yaml
# docker-compose.yml
version: '3.8'
services:
  n8n:
    image: n8nio/n8n
    ports:
      - "5678:5678"
    volumes:
      - n8n_data:/home/node/.n8n
  
  api:
    build: ./api
    ports:
      - "3001:3001"
    depends_on:
      - n8n
  
  frontend:
    build: ./frontend
    ports:
      - "3000:3000"
    depends_on:
      - api
```

## Success Metrics & Demo Points

### Technical Achievements
- ✅ 4 complete n8n workflows operational
- ✅ AI integration for summarization and communication
- ✅ Real-time workflow orchestration
- ✅ End-to-end patient journey automation

### Demo Highlights
1. **Live Workflow Execution**: Show real-time n8n workflow execution
2. **AI Content Generation**: Demonstrate AI-powered message creation
3. **Escalation Handling**: Show automated escalation to staff
4. **Multi-patient Management**: Handle multiple patient workflows simultaneously

### Value Proposition
- **Time Savings**: Automated administrative tasks
- **Consistency**: Standardized communication workflows
- **Scalability**: n8n-based system can handle growing patient loads
- **Flexibility**: Easy workflow modification without code changes

## Risk Mitigation

### Technical Risks
- **AI API Limits**: Implement fallback text templates
- **n8n Complexity**: Keep workflows simple and well-documented
- **Integration Issues**: Test all connections early and often

### Demo Risks
- **Live Demo Failures**: Prepare recorded backup demonstrations
- **Data Issues**: Have multiple patient scenarios ready
- **Time Constraints**: Prioritize core features over polish

## Future Enhancements (Post-Hackathon)

### Immediate Next Steps
- EHR integration capabilities
- Advanced AI features (sentiment analysis, predictive scheduling)
- Mobile-responsive design
- Multi-language support

### Long-term Vision
- Enterprise-grade security and compliance
- Advanced analytics and reporting
- Integration marketplace for healthcare tools
- Machine learning for workflow optimization
