# Requirements Document

## Introduction

ReRoute is an AI-powered, failure-aware career guidance platform designed specifically for the Indian education ecosystem. The platform helps students discover best-fit career paths by analyzing not only their interests and strengths but also their academic setbacks, particularly failures in competitive exams like JEE, NEET, UPSC, and CUET. The system provides personalized career recommendations, recovery pathways, and alternative career options while emphasizing that one academic setback does not define a student's future.

## Glossary

- **ReRoute_Platform**: The complete AI-powered career guidance system
- **Student**: Primary user seeking career guidance and recommendations
- **Parent**: Secondary user who may access student's guidance reports
- **Academic_Setback**: Failure or underperformance in competitive exams or academic milestones
- **Career_Recommendation**: AI-generated suggestion for career paths based on user profile
- **Recovery_Pathway**: Structured plan to overcome academic setbacks and reach career goals
- **Skill_Gap_Analysis**: Assessment of missing skills required for target career paths
- **Learning_Plan**: Actionable steps to acquire missing skills or knowledge
- **Explainable_AI**: AI system that provides clear, understandable reasoning for its recommendations
- **Tier2_Tier3_User**: Students from smaller cities and rural areas with limited resources
- **Competitive_Exam**: Standardized tests like JEE, NEET, UPSC, CUET, CAT, etc.

## Requirements

### Requirement 1: User Profile and Data Collection

**User Story:** As a student, I want to create a comprehensive profile including my academic history, interests, and constraints, so that I can receive personalized career guidance.

#### Acceptance Criteria

1. WHEN a student registers, THE ReRoute_Platform SHALL collect basic demographic information including name, age, location, and educational background
2. WHEN a student inputs exam results, THE ReRoute_Platform SHALL accept scores from major competitive exams (JEE, NEET, UPSC, CUET, CAT, GATE, etc.)
3. WHEN a student provides interest information, THE ReRoute_Platform SHALL capture interests across multiple domains (technical, creative, social, business, etc.)
4. WHEN a student specifies constraints, THE ReRoute_Platform SHALL record financial limitations, geographic preferences, and family expectations
5. WHEN a student updates their profile, THE ReRoute_Platform SHALL maintain version history and track changes over time

### Requirement 2: AI-Powered Career Recommendation Engine

**User Story:** As a student, I want to receive personalized career recommendations based on my complete profile including setbacks, so that I can explore realistic and achievable career paths.

#### Acceptance Criteria

1. WHEN a complete user profile is available, THE ReRoute_Platform SHALL generate at least 5 personalized career recommendations
2. WHEN analyzing academic setbacks, THE ReRoute_Platform SHALL identify alternative career paths that align with the student's strengths
3. WHEN generating recommendations, THE ReRoute_Platform SHALL consider location-based opportunities and regional job markets
4. WHEN providing career options, THE ReRoute_Platform SHALL include both traditional and emerging career fields
5. WHEN ranking recommendations, THE ReRoute_Platform SHALL prioritize based on fit score, market demand, and achievability given constraints

### Requirement 3: Recovery Pathway Generation

**User Story:** As a student who has experienced academic setbacks, I want to receive structured recovery pathways, so that I can work towards my career goals despite past failures.

#### Acceptance Criteria

1. WHEN a student has academic setbacks, THE ReRoute_Platform SHALL generate specific recovery pathways for each career recommendation
2. WHEN creating recovery pathways, THE ReRoute_Platform SHALL include timeline estimates and milestone checkpoints
3. WHEN suggesting recovery options, THE ReRoute_Platform SHALL provide multiple routes (re-attempt, alternative qualification, skill-based entry)
4. WHEN pathway involves re-attempting exams, THE ReRoute_Platform SHALL suggest preparation strategies and resource recommendations
5. WHEN recovery pathway is complex, THE ReRoute_Platform SHALL break it down into manageable phases with clear next steps

### Requirement 4: Skill Gap Analysis and Learning Plans

**User Story:** As a student, I want to understand what skills I need to develop for my target careers, so that I can create an actionable learning plan.

#### Acceptance Criteria

1. WHEN a career recommendation is selected, THE ReRoute_Platform SHALL identify required skills and competencies
2. WHEN analyzing current skills, THE ReRoute_Platform SHALL compare student's abilities against career requirements
3. WHEN skill gaps are identified, THE ReRoute_Platform SHALL prioritize them based on importance and difficulty
4. WHEN generating learning plans, THE ReRoute_Platform SHALL suggest specific courses, certifications, and practical projects
5. WHEN recommending learning resources, THE ReRoute_Platform SHALL prioritize affordable and accessible options for Tier2_Tier3_Users

### Requirement 5: Explainable AI and Transparency

**User Story:** As a student and parent, I want to understand why specific career recommendations were made, so that I can make informed decisions about my future.

#### Acceptance Criteria

1. WHEN displaying career recommendations, THE ReRoute_Platform SHALL provide clear explanations for each suggestion
2. WHEN explaining recommendations, THE ReRoute_Platform SHALL use simple language understandable by students and parents
3. WHEN showing fit scores, THE ReRoute_Platform SHALL break down the scoring into understandable components (interests, skills, market demand, etc.)
4. WHEN academic setbacks influence recommendations, THE ReRoute_Platform SHALL explain how setbacks were factored into the analysis
5. WHEN users request more details, THE ReRoute_Platform SHALL provide deeper insights into the recommendation logic

### Requirement 6: Location-Based Career Opportunities

**User Story:** As a student from a Tier-2 or Tier-3 city, I want to see career opportunities available in my region, so that I can make realistic career choices.

#### Acceptance Criteria

1. WHEN generating recommendations, THE ReRoute_Platform SHALL include location-specific job market data
2. WHEN displaying opportunities, THE ReRoute_Platform SHALL show both local and remote work possibilities
3. WHEN location constraints are specified, THE ReRoute_Platform SHALL filter recommendations based on geographic preferences
4. WHEN showing salary information, THE ReRoute_Platform SHALL provide location-adjusted compensation data
5. WHEN opportunities are limited locally, THE ReRoute_Platform SHALL suggest pathways to access opportunities in other regions

### Requirement 7: Parent and Family Integration

**User Story:** As a parent, I want to understand and support my child's career decisions, so that I can provide appropriate guidance and resources.

#### Acceptance Criteria

1. WHEN a student grants access, THE ReRoute_Platform SHALL allow parents to view career recommendations and explanations
2. WHEN parents access the platform, THE ReRoute_Platform SHALL provide family-friendly explanations of career paths
3. WHEN family expectations conflict with recommendations, THE ReRoute_Platform SHALL suggest compromise solutions
4. WHEN parents have concerns, THE ReRoute_Platform SHALL provide FAQ sections addressing common parental worries
5. WHEN generating reports, THE ReRoute_Platform SHALL create parent-specific summaries highlighting key insights

### Requirement 8: Accessibility and Inclusivity

**User Story:** As a student from a rural or economically disadvantaged background, I want to access career guidance easily, so that I can improve my future prospects regardless of my circumstances.

#### Acceptance Criteria

1. WHEN users access the platform, THE ReRoute_Platform SHALL work efficiently on low-bandwidth internet connections
2. WHEN displaying content, THE ReRoute_Platform SHALL support multiple Indian languages for better accessibility
3. WHEN users have limited digital literacy, THE ReRoute_Platform SHALL provide intuitive navigation and clear instructions
4. WHEN financial constraints are significant, THE ReRoute_Platform SHALL prioritize free and low-cost career development options
5. WHEN users access from mobile devices, THE ReRoute_Platform SHALL provide full functionality through responsive design

### Requirement 9: Data Privacy and Security

**User Story:** As a student sharing sensitive academic and personal information, I want my data to be secure and private, so that I can trust the platform with my information.

#### Acceptance Criteria

1. WHEN users provide personal information, THE ReRoute_Platform SHALL encrypt all sensitive data in transit and at rest
2. WHEN storing user data, THE ReRoute_Platform SHALL comply with Indian data protection regulations
3. WHEN users request data deletion, THE ReRoute_Platform SHALL permanently remove all personal information within 30 days
4. WHEN sharing data with parents, THE ReRoute_Platform SHALL require explicit student consent
5. WHEN processing data for AI recommendations, THE ReRoute_Platform SHALL anonymize data to protect user privacy

### Requirement 10: Scalability and Performance

**User Story:** As a platform serving millions of Indian students, I want the system to perform reliably under high load, so that all users can access career guidance when needed.

#### Acceptance Criteria

1. WHEN user load increases, THE ReRoute_Platform SHALL automatically scale resources to maintain response times under 3 seconds
2. WHEN generating AI recommendations, THE ReRoute_Platform SHALL complete processing within 30 seconds for complex profiles
3. WHEN multiple users access simultaneously, THE ReRoute_Platform SHALL maintain system availability above 99.5%
4. WHEN data storage grows, THE ReRoute_Platform SHALL efficiently manage and archive historical user data
5. WHEN system updates are deployed, THE ReRoute_Platform SHALL maintain zero-downtime deployment capabilities