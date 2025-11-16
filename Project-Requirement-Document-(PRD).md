# MyData NG - Product Requirements Document (PRD)

**Document Version:** 1.0  
**Last Updated:** November 2025  
**Project Name:** MyData NG - NDPR Compliance Tool  
**Target Market:** Nigeria (Nigerian Citizens & Businesses)

---

## 1. Executive Summary

MyData NG is a privacy policy analysis platform that leverages AI to help Nigerian citizens and businesses understand their data rights under the **Nigeria Data Protection Regulation (NDPR)**. The platform uses Groq's LLM API to analyze privacy policies and provide NDPR compliance scores with actionable insights.

---

## 2. Project Overview

### 2.1 Vision
Empower Nigerian citizens to understand what data organizations collect, how it's used, and their rights under NDPR through AI-powered plain language analysis.

### 2.2 Mission
- Provide accessible privacy policy analysis for everyday users
- Educate Nigerians about NDPR compliance and data rights
- Help organizations understand and improve their privacy practices

---

## 3. Core Features Implemented

### 3.1 User Authentication System
**Status:** ✅ Implemented

- **Email/Password Registration** - Users can create accounts with email validation
- **Email/Password Login** - Secure login with JWT authentication
- **OTP Verification** - Email-based OTP verification for account security
- **Password Reset** - Forgot password and reset functionality
- **Session Management** - JWT-based token system with refresh tokens
- **Protected Routes** - Authentication middleware to protect API endpoints

**Technical Implementation:**
- MongoDB for user data storage
- JWT tokens (7-day expiration)
- Refresh tokens (30-day expiration)
- Password hashing with bcrypt

---

### 3.2 AI Policy Analysis Engine
**Status:** ✅ Implemented

- **Single Policy Analysis** - Users can submit privacy policies for analysis
- **NDPR Compliance Scoring** - AI-generated compliance score (0-100)
- **JSON Response Format** - Structured analysis data including:
  - Summary in plain language
  - Data collection details
  - Retention periods
  - Third-party sharing practices
  - User rights information
  - Risk flags and recommendations

**Technical Implementation:**
- Groq LLM API (llama-3.3-70b-versatile model)
- Backend endpoint: `POST /api/v1/analyze-policy`
- 2,500 max tokens for detailed analysis
- JSON parsing with error handling

**Supported Analysis Fields:**
```json
{
  "summary": "Plain language overview",
  "ndprScore": 0-100,
  "dataCollected": ["array of data types"],
  "retentionPeriod": "duration or 'Not specified'",
  "thirdPartySharing": "description",
  "safeToProceed": ["array of safe practices"],
  "proceed_with_caution": ["array with recommendations"],
  "red_flags": ["array of risks"],
  "user_rights": ["array of rights"],
  "recommendations": ["array of improvements"]
}
```

---

### 3.3 Batch Policy Analysis
**Status:** ✅ Implemented

- **Multiple Policy Processing** - Analyze up to 5 policies in a single batch request
- **Parallel Processing** - Concurrent analysis of multiple policies
- **Result Aggregation** - Returns success/failure status for each policy
- **Error Handling** - Graceful failure handling for individual policies

**Technical Implementation:**
- Endpoint: `POST /api/v1/analyze-policies/batch`
- Maximum 5 policies per request
- Promise.allSettled for concurrent processing

---

### 3.4 Policy Comparison Tool
**Status:** ✅ Implemented

- **Compare Two Policies** - Side-by-side analysis of two privacy policies
- **Comparative Insights** - AI-generated comparison highlighting key differences
- **Winner Determination** - Which policy is better for users
- **Key Differences** - Array of specific differences between policies

**Technical Implementation:**
- Endpoint: `POST /api/v1/compare-policies`
- Sequential analysis of both policies
- AI-driven comparison using Groq LLM

---

### 3.5 User Interface - Policy Analyzer
**Status:** ✅ Implemented

- **Organization Input** - Users specify the organization name
- **Policy Text Upload** - Large text area for pasting privacy policies (minimum 100 characters)
- **Industry Selection** - Dropdown with industry categories:
  - Fintech
  - Banking
  - Healthcare
  - E-commerce
  - Telecom
  - Education
  - Government
  - Other

- **Language Selection** - Analysis language preferences:
  - English
  - Nigerian Pidgin
  - Yoruba
  - Igbo
  - Hausa

- **Real-time Validation** - Character count with minimum requirement feedback
- **Loading States** - Visual feedback during analysis
- **Error Handling** - Clear error messages for user guidance

**Technical Implementation:**
- React-based frontend
- Lucide icons for UI
- Responsive design with gradient backgrounds
- Form validation before submission

---

### 3.6 Analysis Results Display
**Status:** ✅ Implemented

- **Compliance Score Display** - Large prominent score with color coding
  - Green (85+): Excellent
  - Yellow (70-84): Good
  - Orange (50-69): Fair
  - Red (<50): Poor

- **Progress Visualization** - Visual bar showing compliance progress
- **Summary Section** - Plain language overview of analysis
- **Data Collected** - Bulleted list of data types collected
- **Red Flags Section** - High-priority compliance issues with severity levels
- **User Rights** - List of rights under NDPR
- **Recommendations** - Actionable improvement suggestions

---

### 3.7 Export Functionality
**Status:** ✅ Implemented

- **JSON Export** - Download analysis report as JSON file
- **Timestamped Reports** - Includes analysis date and metadata
- **Filename Generation** - Auto-generated names based on organization

---

## 4. Technical Architecture

### 4.1 Backend Stack
- **Framework:** Express.js (Node.js)
- **Database:** MongoDB Atlas
- **Authentication:** JWT with refresh tokens
- **AI/LLM:** Groq API (llama-3.3-70b-versatile)
- **Logging:** Custom logger utility
- **Environment:** Node.js v22+

### 4.2 Frontend Stack
- **Framework:** React 18
- **Styling:** Inline CSS with gradient effects
- **Icons:** Lucide React
- **HTTP Client:** Fetch API
- **Build Tool:** Vite or Create React App

### 4.3 API Endpoints Implemented

**Authentication:**
- `POST /api/v1/auth/login` - User login
- `POST /api/v1/auth/register` - User registration
- `POST /api/v1/auth/verify-otp` - OTP verification
- `POST /api/v1/auth/forgot-password` - Password reset request
- `POST /api/v1/auth/reset-password` - Password reset
- `POST /api/v1/auth/logout` - User logout
- `POST /api/v1/auth/refresh` - Refresh token

**Policy Analysis:**
- `POST /api/v1/analyze-policy` - Single policy analysis
- `POST /api/v1/analyze-policies/batch` - Batch policy analysis
- `POST /api/v1/compare-policies` - Compare two policies

**System:**
- `GET /api/health` - Health check
- `GET /api/debug` - Debug information

---

## 5. Database Schema

### 5.1 User Collection
```
{
  _id: ObjectId,
  email: String,
  password: String (hashed),
  organizationName: String,
  createdAt: Date,
  updatedAt: Date,
  verified: Boolean,
  otpToken: String,
  otpExpiry: Date
}
```

### 5.2 Policy Analysis Collection
```
{
  _id: ObjectId,
  userId: ObjectId,
  organizationName: String,
  industry: String,
  policyText: String,
  ndprScore: Number,
  analysis: Object,
  createdAt: Date,
  updatedAt: Date
}
```

---

## 6. NDPR Compliance Mapping

The tool analyzes policies against these NDPR principles:

1. **Data Minimization** - Only collecting necessary data
2. **Purpose Limitation** - Using data only for stated purposes
3. **Lawfulness of Processing** - Legal basis for data collection
4. **Storage Limitation** - Defined retention periods
5. **Data Subject Rights** - Right to access, delete, withdraw consent
6. **Security Measures** - Data protection mechanisms

---

## 7. Security & Privacy

### 7.1 Implementation
- **Passwords:** Bcrypt hashing
- **Tokens:** JWT with secure expiration
- **Data Transmission:** HTTPS/TLS
- **CORS:** Restricted to localhost during development
- **Input Validation:** Policy text minimum 100 characters
- **Rate Limiting:** Configurable request limits

### 7.2 Data Storage
- MongoDB Atlas with encryption at rest
- User data isolated by authentication
- Analysis results associated with user ID

---

## 8. Performance Considerations

- **API Response Time:** <5 seconds for single policy analysis
- **Concurrent Requests:** Support for multiple simultaneous analyses
- **Batch Processing:** Up to 5 policies per batch request
- **Token Limits:** 2,500 max tokens per analysis for accuracy

---

## 9. Error Handling

### 9.1 User-Facing Errors
- Missing required fields validation
- Policy text length validation (minimum 100 characters)
- Network error messages with suggestions
- Backend error details in development mode

### 9.2 System Errors
- JSON parsing errors with logging
- API authentication failures
- Rate limit exceeded handling
- Graceful degradation for batch failures

---

## 10. Current Limitations & Known Issues

### 10.1 Limitations
- Batch analysis limited to 5 policies per request
- Analysis based on English policy text (language selection UI only)
- No persistent storage of previous analyses visible in UI
- No user dashboard to view historical analyses

### 10.2 Known Issues
- WebSocket connection errors (not implemented)
- Policy text must be manually copied/pasted
- No PDF/file upload support
- Frontend data validation needs debugging with backend

---

## 11. Future Roadmap

### Phase 2 (Planned)
- [ ] PDF file upload support
- [ ] Automated policy monitoring
- [ ] Multi-policy organization dashboards
- [ ] Email notifications for compliance changes
- [ ] API for third-party integrations

### Phase 3 (Future)
- [ ] Machine learning model for improved accuracy
- [ ] Mobile app development
- [ ] Automated remediation suggestions
- [ ] Integration with NITDA compliance reporting

---

## 12. Deployment

### 12.1 Environment Variables Required
```
NODE_ENV=development
GROQ_API_KEY=<your-groq-api-key>
PORT=5000
MONGODB_URI=<your-mongodb-atlas-url>
JWT_SECRET=<your-jwt-secret>
JWT_REFRESH_SECRET=<your-refresh-secret>
FRONTEND_URL=http://localhost:3000
```

### 12.2 Deployment Checklist
- [ ] Environment variables configured
- [ ] MongoDB connection verified
- [ ] Groq API key validated
- [ ] CORS properly configured
- [ ] Frontend and backend ports set correctly
- [ ] Error logging enabled

---

## 13. Testing & Quality Assurance

### 13.1 Tested Features
- ✅ User authentication flow
- ✅ Single policy analysis
- ✅ Batch policy analysis
- ✅ Policy comparison
- ✅ API error handling
- ✅ JSON response parsing

### 13.2 Testing Recommendations
- Unit tests for analysis logic
- Integration tests for API endpoints
- E2E tests for user workflows
- Load testing for batch requests

---

## 14. Documentation

### 14.1 API Documentation
- All endpoints documented in code
- Request/response examples in artifact files
- Error codes and meanings specified

### 14.2 Setup Documentation
- Backend setup in server.js
- Frontend setup in PolicyAnalyzer.jsx
- Environment configuration in .env.example

---

## 15. Success Metrics

- Policy analysis accuracy against NDPR standards
- User adoption rate
- Average compliance score improvements
- User satisfaction with plain language explanations
- API response time consistency

---

## 16. Conclusion

MyData NG provides Nigerian citizens and businesses with an AI-powered tool to understand privacy policies through the lens of NDPR compliance. The implemented features create a solid foundation for policy analysis and user education, with clear paths for future expansion and enhancement.