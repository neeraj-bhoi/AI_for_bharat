# Design Document: ReRoute Career Guidance Platform

## Overview

ReRoute is a serverless, AI-powered career guidance platform specifically designed for the Indian education ecosystem. The platform addresses the unique challenges faced by students who experience academic setbacks, particularly failures in competitive exams like JEE, NEET, UPSC, and CUET. 

The system leverages machine learning recommendation engines, natural language processing for explainable AI, and a comprehensive understanding of the Indian job market to provide personalized career pathways. The platform emphasizes that academic setbacks are not career endpoints but opportunities for redirection toward equally fulfilling career paths.

Key design principles:
- **Failure-Aware**: Treats academic setbacks as valuable data points rather than disqualifiers
- **Culturally Contextual**: Designed specifically for Indian education system and family dynamics
- **Accessible**: Optimized for Tier-2, Tier-3, and rural users with limited resources
- **Explainable**: Provides clear reasoning that students and parents can understand
- **Scalable**: Serverless architecture to handle millions of users cost-effectively

## Architecture

### High-Level Architecture

The platform follows a serverless microservices architecture on AWS, designed for automatic scaling and cost optimization:

```mermaid
graph TB
    subgraph "Client Layer"
        WEB[Web Application]
        MOBILE[Mobile App]
    end
    
    subgraph "API Gateway Layer"
        APIGW[AWS API Gateway]
    end
    
    subgraph "Authentication"
        COGNITO[AWS Cognito]
    end
    
    subgraph "Core Services"
        PROFILE[Profile Service]
        RECOMMEND[Recommendation Engine]
        PATHWAY[Recovery Pathway Service]
        SKILL[Skill Analysis Service]
        EXPLAIN[Explainable AI Service]
    end
    
    subgraph "Data Layer"
        DYNAMO[DynamoDB]
        S3[S3 Storage]
        OPENSEARCH[OpenSearch]
    end
    
    subgraph "ML/AI Layer"
        SAGEMAKER[SageMaker]
        BEDROCK[Amazon Bedrock]
        LAMBDA_ML[ML Lambda Functions]
    end
    
    subgraph "External Data"
        JOBAPI[Job Market APIs]
        EDUAPI[Education APIs]
        SALARY[Salary Data APIs]
    end
    
    WEB --> APIGW
    MOBILE --> APIGW
    APIGW --> COGNITO
    APIGW --> PROFILE
    APIGW --> RECOMMEND
    APIGW --> PATHWAY
    APIGW --> SKILL
    APIGW --> EXPLAIN
    
    PROFILE --> DYNAMO
    RECOMMEND --> SAGEMAKER
    RECOMMEND --> BEDROCK
    PATHWAY --> LAMBDA_ML
    SKILL --> OPENSEARCH
    EXPLAIN --> BEDROCK
    
    RECOMMEND --> JOBAPI
    RECOMMEND --> EDUAPI
    RECOMMEND --> SALARY
    
    SAGEMAKER --> S3
    LAMBDA_ML --> DYNAMO
```

### Service Architecture Patterns

**Event-Driven Architecture**: Services communicate through AWS EventBridge for loose coupling and scalability.

**CQRS Pattern**: Separate read and write operations for optimal performance:
- Write operations: Profile updates, recommendation requests
- Read operations: Career recommendations, pathway displays, skill gap reports

**Circuit Breaker Pattern**: Implemented for external API calls to ensure system resilience when third-party services are unavailable.

## Components and Interfaces

### 1. User Profile Service

**Responsibility**: Manages comprehensive user profiles including academic history, interests, constraints, and setbacks.

**Key Functions**:
- Profile creation and updates with versioning
- Academic setback analysis and categorization
- Interest and skill assessment processing
- Constraint validation and normalization

**API Endpoints**:
```
POST /api/v1/profile - Create user profile
PUT /api/v1/profile/{userId} - Update profile
GET /api/v1/profile/{userId} - Retrieve profile
GET /api/v1/profile/{userId}/history - Get profile change history
```

**Data Model**:
```json
{
  "userId": "string",
  "demographics": {
    "age": "number",
    "location": "object",
    "educationLevel": "string"
  },
  "academicHistory": {
    "examResults": [
      {
        "examType": "JEE|NEET|UPSC|CUET|CAT|GATE",
        "year": "number",
        "score": "number",
        "percentile": "number",
        "attempts": "number"
      }
    ],
    "academicGaps": ["object"]
  },
  "interests": ["string"],
  "skills": ["object"],
  "constraints": {
    "financial": "object",
    "geographic": "object",
    "family": "object"
  },
  "version": "number",
  "lastUpdated": "timestamp"
}
```

### 2. AI Recommendation Engine

**Responsibility**: Generates personalized career recommendations using machine learning models trained on Indian job market data and academic pathways.

**Core ML Models**:
- **Career Matching Model**: Collaborative filtering + content-based recommendation
- **Setback Analysis Model**: Analyzes academic failures to identify alternative strengths
- **Market Demand Predictor**: Forecasts career opportunities based on location and trends
- **Fit Score Calculator**: Multi-factor scoring considering interests, skills, constraints, and market demand

**Key Functions**:
- Multi-factor career recommendation generation
- Real-time fit score calculation
- Alternative pathway identification for academic setbacks
- Location-based opportunity filtering

**API Endpoints**:
```
POST /api/v1/recommendations/generate - Generate career recommendations
GET /api/v1/recommendations/{userId} - Get cached recommendations
POST /api/v1/recommendations/feedback - Submit user feedback for model improvement
```

**Recommendation Algorithm**:
1. **Profile Analysis**: Extract features from user profile including setbacks
2. **Similarity Matching**: Find similar successful career transitions from historical data
3. **Market Alignment**: Filter recommendations based on current job market demand
4. **Constraint Filtering**: Apply financial, geographic, and family constraints
5. **Scoring & Ranking**: Calculate fit scores and rank recommendations

### 3. Recovery Pathway Service

**Responsibility**: Creates structured, actionable pathways for students to recover from academic setbacks and reach their career goals.

**Key Functions**:
- Multi-route pathway generation (re-attempt, alternative qualification, skill-based entry)
- Timeline estimation with milestone tracking
- Resource recommendation (courses, books, mentors)
- Progress tracking and pathway adjustment

**Pathway Types**:
- **Re-attempt Pathway**: Structured preparation for exam retakes
- **Alternative Qualification**: Different educational routes to same career
- **Skill-based Entry**: Direct skill development for industry entry
- **Hybrid Pathway**: Combination of education and skill development

**API Endpoints**:
```
POST /api/v1/pathways/generate - Generate recovery pathways
GET /api/v1/pathways/{userId}/{careerPath} - Get specific pathway
PUT /api/v1/pathways/{pathwayId}/progress - Update pathway progress
```

### 4. Skill Gap Analysis Service

**Responsibility**: Identifies skill gaps between current abilities and target career requirements, providing actionable learning plans.

**Key Functions**:
- Current skill assessment through various methods (self-assessment, portfolio analysis, test results)
- Target career skill requirement mapping
- Gap identification and prioritization
- Learning resource recommendation with cost and accessibility filters

**Skill Assessment Methods**:
- Self-reported skill levels with validation questions
- Portfolio/project analysis using NLP
- Integration with online assessment platforms
- Academic transcript analysis

**API Endpoints**:
```
POST /api/v1/skills/assess - Assess current skills
GET /api/v1/skills/gaps/{userId}/{careerPath} - Get skill gaps for career
POST /api/v1/skills/learning-plan - Generate learning plan
```

### 5. Explainable AI Service

**Responsibility**: Provides clear, understandable explanations for AI recommendations that both students and parents can comprehend.

**Key Functions**:
- Recommendation reasoning generation
- Multi-language explanation support
- Parent-friendly report generation
- Interactive explanation interfaces

**Explanation Components**:
- **Fit Score Breakdown**: Visual breakdown of how fit scores are calculated
- **Strength Identification**: Clear articulation of student's strengths despite setbacks
- **Market Rationale**: Explanation of why certain careers are recommended based on market trends
- **Pathway Logic**: Step-by-step reasoning for recommended recovery pathways

**API Endpoints**:
```
GET /api/v1/explanations/{recommendationId} - Get recommendation explanation
GET /api/v1/explanations/parent-report/{userId} - Generate parent-friendly report
POST /api/v1/explanations/clarify - Ask follow-up questions about recommendations
```

### 6. Location Intelligence Service

**Responsibility**: Provides location-specific career opportunities, salary data, and market insights for different regions of India.

**Key Functions**:
- Regional job market analysis
- Salary benchmarking by location
- Remote work opportunity identification
- Migration pathway suggestions for better opportunities

**Data Sources**:
- Job portal APIs (Naukri, LinkedIn, Indeed India)
- Government employment data
- Industry reports and surveys
- Salary survey data

## Data Models

### User Profile Schema
```json
{
  "userId": "uuid",
  "personalInfo": {
    "name": "string",
    "age": "number",
    "gender": "string",
    "location": {
      "state": "string",
      "city": "string",
      "tier": "1|2|3|rural"
    }
  },
  "academicProfile": {
    "currentEducation": "string",
    "examHistory": [
      {
        "examName": "string",
        "year": "number",
        "score": "number",
        "percentile": "number",
        "attemptNumber": "number",
        "subjects": ["object"]
      }
    ],
    "academicGaps": [
      {
        "type": "dropYear|examFailure|courseChange",
        "duration": "string",
        "reason": "string",
        "activities": ["string"]
      }
    ]
  },
  "interestsAndAptitude": {
    "interests": ["string"],
    "aptitudeScores": {
      "logical": "number",
      "verbal": "number",
      "numerical": "number",
      "spatial": "number",
      "creative": "number"
    },
    "personalityTraits": ["string"]
  },
  "constraints": {
    "financial": {
      "familyIncome": "range",
      "educationBudget": "number",
      "scholarshipEligibility": ["string"]
    },
    "geographic": {
      "preferredLocations": ["string"],
      "mobilityConstraints": "string",
      "languagePreferences": ["string"]
    },
    "family": {
      "expectations": ["string"],
      "supportLevel": "high|medium|low",
      "culturalFactors": ["string"]
    }
  }
}
```

### Career Recommendation Schema
```json
{
  "recommendationId": "uuid",
  "userId": "uuid",
  "generatedAt": "timestamp",
  "recommendations": [
    {
      "careerPath": "string",
      "fitScore": "number",
      "confidenceLevel": "high|medium|low",
      "reasoning": {
        "strengthsAlignment": ["string"],
        "marketDemand": "object",
        "setbackMitigation": "string",
        "constraintCompatibility": "object"
      },
      "pathways": [
        {
          "pathwayType": "reAttempt|alternative|skillBased|hybrid",
          "timeline": "string",
          "milestones": ["object"],
          "resources": ["object"],
          "estimatedCost": "object"
        }
      ],
      "marketInsights": {
        "salaryRange": "object",
        "jobGrowth": "number",
        "locationOpportunities": ["object"],
        "skillDemand": ["string"]
      }
    }
  ]
}
```

### Skill Gap Analysis Schema
```json
{
  "analysisId": "uuid",
  "userId": "uuid",
  "careerPath": "string",
  "currentSkills": [
    {
      "skillName": "string",
      "proficiencyLevel": "beginner|intermediate|advanced|expert",
      "assessmentMethod": "selfReported|tested|verified",
      "lastUpdated": "timestamp"
    }
  ],
  "requiredSkills": [
    {
      "skillName": "string",
      "importanceLevel": "critical|important|nice-to-have",
      "minimumProficiency": "string",
      "marketDemand": "high|medium|low"
    }
  ],
  "skillGaps": [
    {
      "skillName": "string",
      "currentLevel": "string",
      "requiredLevel": "string",
      "priority": "high|medium|low",
      "estimatedLearningTime": "string",
      "learningResources": [
        {
          "resourceType": "course|book|project|certification",
          "name": "string",
          "provider": "string",
          "cost": "number",
          "duration": "string",
          "accessibility": "online|offline|hybrid",
          "language": "string"
        }
      ]
    }
  ]
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

The following properties ensure the ReRoute platform operates correctly across all user scenarios and data inputs:

### Property 1: Profile Data Integrity
*For any* user registration or profile update, all required demographic, academic, interest, and constraint data should be properly captured, validated, and stored with version history maintained.
**Validates: Requirements 1.1, 1.2, 1.3, 1.4, 1.5**

### Property 2: Recommendation Generation Completeness
*For any* complete user profile, the system should generate at least 5 personalized career recommendations that consider academic setbacks, location opportunities, and include both traditional and emerging career fields.
**Validates: Requirements 2.1, 2.2, 2.3, 2.4**

### Property 3: Recommendation Ranking Consistency
*For any* set of career recommendations, they should be consistently ranked based on fit score, market demand, and achievability given user constraints.
**Validates: Requirements 2.5**

### Property 4: Recovery Pathway Generation
*For any* user profile with academic setbacks, specific recovery pathways should be generated for each career recommendation, including multiple route options (re-attempt, alternative qualification, skill-based entry) with timelines and milestones.
**Validates: Requirements 3.1, 3.2, 3.3, 3.4, 3.5**

### Property 5: Skill Gap Analysis Completeness
*For any* selected career recommendation, the system should identify required skills, compare against current abilities, prioritize gaps, and generate actionable learning plans with appropriate resource recommendations.
**Validates: Requirements 4.1, 4.2, 4.3, 4.4, 4.5**

### Property 6: Explanation Transparency
*For any* career recommendation, clear explanations should be provided including fit score breakdowns, setback analysis (when applicable), and detailed insights available on request.
**Validates: Requirements 5.1, 5.3, 5.4, 5.5**

### Property 7: Location Intelligence Integration
*For any* user location, recommendations should include location-specific job market data, both local and remote opportunities, proper geographic filtering, location-adjusted salary data, and migration pathways when local opportunities are limited.
**Validates: Requirements 6.1, 6.2, 6.3, 6.4, 6.5**

### Property 8: Parent Access Control
*For any* parent access request, the system should properly verify student consent, provide family-friendly explanations, suggest compromise solutions for conflicts, and generate parent-specific reports.
**Validates: Requirements 7.1, 7.2, 7.3, 7.5**

### Property 9: Accessibility and Inclusivity
*For any* user with financial constraints or accessing from mobile devices, the system should prioritize affordable options, support multiple Indian languages, and provide full functionality through responsive design.
**Validates: Requirements 8.2, 8.4, 8.5**

### Property 10: Data Security and Privacy
*For any* user data, it should be properly encrypted in transit and at rest, data deletion requests should be processed within 30 days, parent data sharing should require explicit consent, and AI processing should use anonymized data.
**Validates: Requirements 9.1, 9.3, 9.4, 9.5**

### Property 11: Processing Time Limits
*For any* AI recommendation generation request, processing should complete within 30 seconds even for complex user profiles.
**Validates: Requirements 10.2**

## Error Handling

### Input Validation Errors
- **Invalid Exam Scores**: Graceful handling of out-of-range or impossible exam scores with user-friendly error messages
- **Incomplete Profiles**: Clear guidance on missing required information with progressive disclosure
- **Constraint Conflicts**: Detection and resolution suggestions for conflicting user constraints

### External Service Failures
- **Job Market API Failures**: Fallback to cached data with appropriate user notifications
- **ML Model Unavailability**: Graceful degradation to rule-based recommendations with reduced confidence scores
- **Third-party Authentication Issues**: Alternative authentication methods and clear error messaging

### Data Consistency Errors
- **Profile Version Conflicts**: Automatic conflict resolution with user notification for manual review
- **Recommendation Staleness**: Automatic refresh triggers and cache invalidation strategies
- **Skill Database Inconsistencies**: Data validation and correction workflows

### Performance Degradation
- **High Load Scenarios**: Request queuing with estimated wait times and priority handling for critical operations
- **Memory Constraints**: Efficient data pagination and lazy loading strategies
- **Network Issues**: Offline capability for core features and intelligent retry mechanisms

## Testing Strategy

### Dual Testing Approach

The ReRoute platform requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests** focus on:
- Specific examples of successful career recommendations for known user profiles
- Edge cases like users with multiple exam failures or extreme constraint combinations
- Integration points between services (profile → recommendation → pathway generation)
- Error conditions and boundary value testing
- Parent access control scenarios and consent management

**Property-Based Tests** focus on:
- Universal properties that hold across all user profiles and recommendation scenarios
- Comprehensive input coverage through randomized user profile generation
- Invariant validation across different user demographics and academic backgrounds
- Data integrity and consistency across service boundaries

### Property-Based Testing Configuration

**Testing Framework**: Use Hypothesis (Python) or fast-check (TypeScript/JavaScript) for property-based testing
**Test Configuration**: Minimum 100 iterations per property test to ensure statistical confidence
**Test Tagging**: Each property test must reference its design document property using the format:
**Feature: reroute-career-platform, Property {number}: {property_text}**

### Test Data Strategy

**Synthetic User Profiles**: Generate realistic user profiles covering:
- All major competitive exams (JEE, NEET, UPSC, CUET, CAT, GATE)
- Various academic setback scenarios and combinations
- Different geographic locations (Tier-1, Tier-2, Tier-3, rural)
- Diverse constraint combinations (financial, family, geographic)
- Multiple interest and skill combinations

**Mock External Services**: Comprehensive mocking of:
- Job market APIs with various response scenarios
- Salary data services with location-specific variations
- Educational resource APIs with availability and cost data
- ML model responses with different confidence levels

### Integration Testing

**End-to-End User Journeys**:
- Complete user onboarding through recommendation generation
- Academic setback recovery pathway creation and tracking
- Parent access and report generation workflows
- Multi-language accessibility testing

**Performance Testing**:
- Load testing with simulated user profiles from different regions
- Recommendation generation performance under various profile complexities
- Database performance with large-scale user data
- API response time validation under concurrent access

### Security Testing

**Data Protection Validation**:
- Encryption verification for data in transit and at rest
- Access control testing for parent-student data sharing
- Data anonymization verification for AI processing
- GDPR/Indian data protection compliance testing

**Authentication and Authorization**:
- Multi-factor authentication flow testing
- Role-based access control validation
- Session management and timeout testing
- API security and rate limiting validation