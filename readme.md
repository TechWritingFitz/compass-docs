# Stitcher

> AI-powered regulatory compliance platform for medical device documentation

**Stitcher** is a lightweight, intelligent content management system designed specifically for early-stage medical device startups. We provide a simple, affordable, and compliant platform to connect usability testing with compliance and audit documentation processes, eliminating the ambiguity, high costs, and fragmented record-keeping associated with these critical operations.

## 🎯 Vision

Create an alternative that does for technical documentation and user testing in medical device startups what Revolut, Shopify, and WordPress did for their industries: **disrupt, simplify, and democratize**.

## 🏥 The Problem

Medical device and IVD startups face significant documentation challenges that cost the industry **$25-36 billion annually**:

- **Fragmented Workflows**: Documents scattered across email, drives, and folders with no version control
- **Regulatory Overhead**: Manual, stressful processes to demonstrate traceability for auditors
- **Prohibitive Software Costs**: Enterprise solutions cost €15,000-€50,000+ annually
- **Wasted Resources**: Up to €20,000 per technical employee per year in lost productivity
- **Founder Burnout**: Key personnel spending valuable time on administrative tasks instead of product development

## ✨ Solution

Stitcher addresses these pain points through:

### Core Features

- **📄 Intelligent Document Processing**: Automated PDF text extraction using coordinate-based parsing
- **🧠 Content Intelligence**: AI-powered analysis for content reuse, similarity detection, and regulatory compliance
- **✏️ Writing Assistant**: Real-time regulatory compliance checking with FDA/ISO standards
- **📊 Compliance Scoring**: Automated assessment against regulatory frameworks (21 CFR 820, ISO 13485)
- **🔍 Content Comparison**: Advanced similarity detection and version control
- **📋 Audit Trail**: Comprehensive activity logging for regulatory compliance

### Key Benefits

- **Lightweight & Intuitive**: Clean, modern UI focused on core documentation tasks
- **Affordable & Predictable**: SaaS pricing designed for startup budgets
- **Intelligent & Compliant**: Structured around regulatory frameworks (DHF, DMR)
- **Integrated**: Connects with existing tools like Jira for automated workflows

## 🏗️ Technical Architecture

### Backend Stack

- **Framework**: FastAPI (Python 3.11+)
- **Database**: PostgreSQL with async SQLAlchemy
- **Document Processing**: PyMuPDF for coordinate-based PDF extraction
- **AI/ML**: Content similarity analysis, regulatory pattern matching
- **Authentication**: Multi-tenant architecture with API key management

### Frontend Stack

- **HTML5/CSS3/JavaScript**: Modern, responsive design
- **Real-time Updates**: Dynamic content analysis and suggestions
- **Progressive Enhancement**: Works across devices and browsers

### Database Schema

```sql
-- Core document management
ifu_documents (id, company_id, part_number, version, language, metadata)
content_panels (id, document_id, panel_number, type, content_text, content_hash)

-- Intelligence features  
content_repository (id, company_id, content_hash, usage_count, regulatory_tags)
content_similarities (id, content_a_hash, content_b_hash, similarity_score)

-- Compliance & audit
activity_logs (id, company_id, action, entity_type, compliance_impact, timestamp)
document_drafts (id, company_id, title, content, compliance_status)
```

## 🚀 Getting Started

### Prerequisites

- Python 3.11+
- PostgreSQL 12+
- Git

### Local Development Setup

1. **Clone the repository**

```bash
git clone https://github.com/your-username/stitcher.git
cd stitcher
```

2. **Set up virtual environment**

```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. **Install dependencies**

```bash
pip install -r requirements.txt
```

4. **Configure database**

```bash
# Set environment variable
export DATABASE_URL="postgresql+asyncpg://user:password@localhost/stitcher"
```

5. **Run the application**

```bash
python main.py
```

6. **Access the application**

- Main application: <http://localhost:8000>
- API documentation: <http://localhost:8000/docs>
- Dashboard: <http://localhost:8000/dashboard.html>

### Company Setup

1. Create a new company account via the landing page
2. Use the generated API key for all subsequent requests
3. Upload your first IFU document to begin processing

## 📁 Project Structure

```txt
stitcher/
├── main.py                 # FastAPI application and routes
├── static1/               # Frontend assets
│   ├── index.html         # Landing page & onboarding
│   ├── dashboard.html     # Main document management
│   ├── viewer.html        # Document viewer
│   ├── content-intelligence.html  # AI insights
│   └── writing-assistant.html     # Compliance checker
├── layout_configs/        # PDF extraction templates
│   └── glucose_test_layout.json
├── uploads/              # Document storage (local development)
├── requirements.txt      # Python dependencies
├── runtime.txt          # Python version specification
└── README.md           # This file
```

## 🔧 Key Components

### Document Processing Pipeline

1. **Upload**: Multi-tenant document upload with metadata
2. **Extract**: Coordinate-based PDF text extraction using layout templates
3. **Structure**: Content organized into panels with type classification
4. **Analyze**: AI-powered content intelligence and similarity detection
5. **Store**: Secure, auditable storage with full history tracking

### Content Intelligence Engine

- **Similarity Detection**: Identifies reusable content across documents
- **Regulatory Analysis**: Checks compliance against FDA/ISO standards
- **Usage Tracking**: Monitors content reuse patterns for optimization
- **Automated Suggestions**: Recommends improvements and standardization

### Writing Assistant

- **Real-time Analysis**: Live compliance checking as you type
- **Regulatory Patterns**: Detection of required elements (warnings, contraindications)
- **Risk Language**: Identification of problematic marketing claims
- **Auto-fix Suggestions**: One-click compliance improvements

## 🎯 Target Market

**Primary**: Medical device and IVD startups (Seed to Series A) in:

- Ireland and EU
- North America
- 500-800 companies funded annually

**Use Cases**:

- Instructions for Use (IFU) management
- Design History File (DHF) organization
- Quality Management System (QMS) documentation
- Regulatory submission preparation

## 📊 API Endpoints

### Core Document Management

- `POST /api/v1/ifu/upload` - Upload and process documents
- `GET /api/v1/ifu/{document_id}` - Retrieve document details
- `GET /api/v1/company/{slug}/documents` - List company documents

### Content Intelligence

- `POST /api/v1/company/{slug}/process-content` - Build content intelligence
- `GET /api/v1/company/{slug}/content-insights` - Get AI insights
- `GET /api/v1/company/{slug}/content-suggestions/{panel_id}` - Content suggestions

### Writing assistant

- `POST /api/v1/writing-assistant/analyze` - Real-time compliance analysis
- `POST /api/v1/writing-assistant/save-draft` - Save document drafts
- `GET /api/v1/writing-assistant/drafts` - List saved drafts

### Administration

- `POST /api/v1/admin/companies` - Create new company (admin)
- `GET /api/v1/logs` - Activity audit trail

## 🔐 Security & Compliance

- **Multi-tenant Architecture**: Complete data isolation between companies
- **API Key Authentication**: Secure access control per company
- **Audit Logging**: Comprehensive activity tracking for regulatory compliance
- **Data Encryption**: Secure storage of sensitive document content
- **HIPAA Alignment**: Privacy-first design for healthcare data

## 📈 Development Roadmap

### Current Status (August 2025)

- ✅ Working prototype with core functionality
- ✅ PDF extraction and content intelligence
- ✅ Multi-tenant architecture
- ✅ Compliance scoring system
- ✅ Writing assistant with real-time analysis

### Phase 1: Market Validation

- [ ] Conduct 20-30 customer discovery interviews
- [ ] Refine MVP feature set based on feedback
- [ ] Establish pricing model and willingness to pay

### Phase 2: Technical Enhancement

- [ ] Enhanced PDF layout templates for broader document support
- [ ] Advanced NLP models for regulatory analysis  
- [ ] Integration with popular tools (Jira, Confluence, etc.)
- [ ] Performance optimization for enterprise scale

### Phase 3: Commercial Launch

- [ ] Professional compliance framework implementation
- [ ] Customer onboarding automation
- [ ] Sales and marketing automation
- [ ] Enterprise security features

## 💡 Innovation Highlights

### Novel PDF Processing

Custom coordinate-based extraction system that preserves document structure and handles complex multi-column layouts typical in medical device documentation.

### Regulatory Intelligence

First-of-its-kind AI system specifically trained on medical device regulatory requirements, providing automated compliance checking against FDA 21 CFR 820, ISO 13485, and EU MDR.

### Content Reuse Optimization

Advanced similarity detection helps companies identify and standardize reusable content, reducing documentation overhead and improving consistency.

## 🤝 Contributing

This is a private commercial project. For collaboration inquiries, please contact the development team.

## 📄 License

Proprietary - All rights reserved.

## 📞 Contact

**Dr. Kieran Fitzpatrick**  
Founder & Lead Developer
📧 [thepitchprofessional@gmail.com]
📱 +353 89 615 8288  

**Company**: Currently in feasibility study phase  
**Location**: Ireland  
**Status**: Seeking LEO feasibility funding for market validation

---

*Stitcher is positioned to disrupt the medical device documentation industry by providing startup-friendly, AI-powered solutions that scale with company growth from early stage through to enterprise level.*
