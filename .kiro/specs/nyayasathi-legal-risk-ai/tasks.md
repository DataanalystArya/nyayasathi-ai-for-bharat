# Implementation Plan: NyayaSathi – Predictive Legal Risk & Civic Protection AI

## Overview

This implementation plan breaks down the NyayaSathi system into incremental, testable steps. The system will be built using TypeScript/Node.js for the backend API, React/Next.js for the frontend PWA, PostgreSQL for structured data, Redis for caching, and integration with external AI services (GPT-4/Claude for simplification, Tesseract for OCR).

The implementation follows a pipeline approach: document upload → OCR extraction → simplification → risk analysis → consequence simulation → fraud detection → roadmap generation. Each major component will be implemented with its core functionality first, followed by property-based tests to verify correctness.

## Tasks

- [ ] 1. Project setup and infrastructure
  - Initialize monorepo with backend (Node.js/TypeScript) and frontend (Next.js/React)
  - Set up PostgreSQL database with initial schema
  - Configure Redis for caching
  - Set up Docker containers for local development
  - Configure environment variables and secrets management
  - Set up testing frameworks (Jest for unit tests, fast-check for property tests)
  - _Requirements: 13.1, 13.2, 13.3_

- [ ] 2. Implement document upload and storage service
  - [ ] 2.1 Create document upload API endpoint
    - Implement file upload handler with multipart/form-data support
    - Add file validation (type, size limits)
    - Generate unique document IDs
    - Store file metadata in PostgreSQL
    - _Requirements: 1.1, 1.2, 1.5, 1.6_


  - [ ]* 2.2 Write property test for file upload validation
    - **Property 1: Valid File Type Acceptance**
    - **Validates: Requirements 1.1, 1.2, 1.6**

  - [ ] 2.3 Implement document encryption and storage
    - Add encryption for files in transit (HTTPS/TLS)
    - Implement encryption at rest using AES-256
    - Store encrypted files in S3-compatible storage
    - _Requirements: 11.1, 11.2_

  - [ ]* 2.4 Write property test for encryption
    - **Property 48: End-to-End Encryption**
    - **Validates: Requirements 11.1, 11.2**

- [ ] 3. Implement OCR text extraction service
  - [ ] 3.1 Set up Tesseract OCR with Hindi and English language packs
    - Install and configure Tesseract
    - Add language data files for Hindi (hin) and English (eng)
    - Create OCR processing queue using message queue
    - _Requirements: 1.1, 1.2, 1.3_

  - [ ] 3.2 Create OCR extraction service
    - Implement text extraction from images (JPG, PNG, HEIC)
    - Implement text extraction from PDFs
    - Calculate OCR confidence scores
    - Detect document language (Hindi/English/mixed)
    - Store extracted text in database
    - _Requirements: 1.3, 1.4, 1.7_

  - [ ]* 3.3 Write property test for extracted text display
    - **Property 2: Extracted Text Display**
    - **Validates: Requirements 1.4**

  - [ ] 3.4 Implement OCR fallback mechanism
    - Add Google Cloud Vision API integration as fallback
    - Implement retry logic for low-confidence extractions
    - Add manual text input option for failed OCR
    - _Requirements: 1.7_

- [ ] 4. Checkpoint - Ensure document upload and OCR pipeline works
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 5. Implement document type identification
  - [ ] 5.1 Create document template database
    - Define templates for common document types (legal notice, FIR, court summons, etc.)
    - Store template patterns and matching rules in database
    - _Requirements: 3.1_

  - [ ] 5.2 Implement template matching service
    - Create pattern matching algorithm for document classification
    - Extract document metadata (dates, amounts, parties, jurisdiction)
    - Calculate match confidence scores
    - _Requirements: 3.1_

- [ ] 6. Implement legal simplification engine
  - [ ] 6.1 Set up LLM API integration
    - Configure GPT-4 or Claude API client
    - Implement rate limiting and retry logic
    - Add request/response caching in Redis
    - _Requirements: 2.1, 2.2_

  - [ ] 6.2 Create simplification prompt templates
    - Design prompts for legal text simplification
    - Add bilingual output requirements (Hindi + English)
    - Include reading level constraints (6th-8th grade)
    - _Requirements: 2.1, 2.4_

  - [ ] 6.3 Implement simplification service
    - Send extracted text to LLM with simplification prompt
    - Parse LLM response into structured format
    - Extract legal terms and generate definitions
    - Organize content by sections and importance
    - Calculate reading level using Flesch-Kincaid metric
    - _Requirements: 2.1, 2.3, 2.4, 2.5, 2.6_

  - [ ]* 6.4 Write property test for bilingual output
    - **Property 3: Bilingual Simplification Output**
    - **Validates: Requirements 2.1, 9.8**

  - [ ]* 6.5 Write property test for legal term definitions
    - **Property 4: Legal Term Definitions**
    - **Validates: Requirements 2.3**

  - [ ]* 6.6 Write property test for reading level
    - **Property 5: Reading Level Compliance**
    - **Validates: Requirements 2.4**

  - [ ]* 6.7 Write property test for section structure
    - **Property 6: Section Structure Preservation**
    - **Validates: Requirements 2.5**

  - [ ]* 6.8 Write property test for original term references
    - **Property 7: Original Term References**
    - **Validates: Requirements 2.6**

- [ ] 7. Implement risk prediction engine
  - [ ] 7.1 Create risk scoring algorithm
    - Implement deadline urgency calculation (40% weight)
    - Implement legal severity scoring (30% weight)
    - Implement financial impact scoring (20% weight)
    - Implement rights impact scoring (10% weight)
    - Calculate total risk score and map to Low/Moderate/High
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.6_

  - [ ] 7.2 Implement risk assessment service
    - Extract temporal information (dates, deadlines)
    - Calculate days remaining for each deadline
    - Apply risk scoring algorithm
    - Generate explanation of risk factors
    - Calculate confidence based on data completeness
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 3.6_

  - [ ]* 7.3 Write property test for valid risk level assignment
    - **Property 8: Valid Risk Level Assignment**
    - **Validates: Requirements 3.1**

  - [ ]* 7.4 Write property test for deadline-based classification
    - **Property 9: Deadline-Based Risk Classification**
    - **Validates: Requirements 3.2, 3.3, 3.4, 3.6**

  - [ ]* 7.5 Write property test for risk explanation
    - **Property 10: Risk Explanation Presence**
    - **Validates: Requirements 3.5**

- [ ] 8. Checkpoint - Ensure simplification and risk assessment work
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 9. Implement consequence simulation engine
  - [ ] 9.1 Create consequence templates database
    - Define consequence timelines for each document type
    - Store event sequences with time intervals
    - Include cost estimates and severity levels
    - _Requirements: 4.1, 4.2, 4.3, 4.4_

  - [ ] 9.2 Implement consequence simulation service
    - Match document to consequence template
    - Generate timeline with 7-day, 30-day, 90-day checkpoints
    - Calculate cumulative costs including penalties
    - Rank scenarios by likelihood
    - Generate plain language explanations
    - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 4.7_

  - [ ]* 9.3 Write property test for timeline structure
    - **Property 11: Consequence Timeline Structure**
    - **Validates: Requirements 4.1**

  - [ ]* 9.4 Write property test for time intervals
    - **Property 12: Standard Time Interval Coverage**
    - **Validates: Requirements 4.2**

  - [ ]* 9.5 Write property test for penalty information
    - **Property 13: Penalty Information Inclusion**
    - **Validates: Requirements 4.3**

  - [ ]* 9.6 Write property test for financial formatting
    - **Property 14: Financial Consequence Formatting**
    - **Validates: Requirements 4.4, 6.7**

  - [ ]* 9.7 Write property test for scenario ordering
    - **Property 15: Scenario Likelihood Ordering**
    - **Validates: Requirements 4.5**

  - [ ]* 9.8 Write property test for likelihood labeling
    - **Property 16: Consequence Likelihood Labeling**
    - **Validates: Requirements 4.7**

- [ ] 10. Implement confidence score calculator
  - [ ] 10.1 Create confidence calculation service
    - Implement OCR quality scoring (25% weight)
    - Implement document recognition scoring (20% weight)
    - Implement data completeness scoring (25% weight)
    - Implement analysis consistency scoring (15% weight)
    - Implement external validation scoring (15% weight)
    - Calculate weighted average for overall confidence
    - Generate confidence-based recommendations
    - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5, 5.6_

  - [ ]* 10.2 Write property test for confidence range validity
    - **Property 17: Confidence Score Range Validity**
    - **Validates: Requirements 5.1**

  - [ ]* 10.3 Write property test for confidence recommendations
    - **Property 18: Confidence-Based Recommendations**
    - **Validates: Requirements 5.2, 5.3, 5.4**

  - [ ]* 10.4 Write property test for confidence explanation
    - **Property 19: Confidence Explanation Presence**
    - **Validates: Requirements 5.5**

  - [ ]* 10.5 Write property test for quality-confidence correlation
    - **Property 20: Quality-Confidence Correlation**
    - **Validates: Requirements 5.6**

- [ ] 11. Implement government fee database and service
  - [ ] 11.1 Create government fee database schema
    - Design fee information table with state/district fields
    - Add fee components table for itemized breakdowns
    - Include source attribution and validity dates
    - _Requirements: 6.1, 6.2, 6.3, 6.4_

  - [ ] 11.2 Populate fee database with initial data
    - Research and collect official government fees
    - Add fees for common services (passport, driving license, etc.)
    - Include state-specific variations
    - Document sources for each fee
    - _Requirements: 6.1, 6.3, 6.4_

  - [ ] 11.3 Implement fee lookup service
    - Create API endpoint for fee queries
    - Implement location-based fee filtering
    - Add fee component breakdown logic
    - Include source attribution in responses
    - Handle missing/outdated fee data gracefully
    - _Requirements: 6.1, 6.2, 6.3, 6.4, 6.5, 6.6, 6.7_

  - [ ]* 11.4 Write property test for fee display
    - **Property 21: Government Fee Display**
    - **Validates: Requirements 6.1**

  - [ ]* 11.5 Write property test for fee breakdown
    - **Property 22: Fee Component Breakdown**
    - **Validates: Requirements 6.2**

  - [ ]* 11.6 Write property test for location-based fees
    - **Property 23: Location-Based Fee Variation**
    - **Validates: Requirements 6.3**

  - [ ]* 11.7 Write property test for fee source attribution
    - **Property 24: Fee Source Attribution**
    - **Validates: Requirements 6.4**

  - [ ]* 11.8 Write property test for optional cost distinction
    - **Property 25: Optional Cost Distinction**
    - **Validates: Requirements 6.6**

- [ ] 12. Checkpoint - Ensure consequence simulation and fee lookup work
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 13. Implement documentation gap detection
  - [ ] 13.1 Create document requirements database
    - Define required documents for each service type
    - Include specifications (e.g., "2 passport-size photos")
    - Mark documents as mandatory or optional
    - Add guidance on where to obtain documents
    - _Requirements: 7.1, 7.4, 7.5_

  - [ ] 13.2 Implement checklist generation service
    - Extract service type from analyzed document
    - Retrieve required documents from database
    - Generate checklist with completion status
    - Calculate readiness assessment
    - _Requirements: 7.1, 7.2, 7.6_

  - [ ] 13.3 Implement checklist state management
    - Create API endpoints for marking items complete
    - Persist checklist state in database
    - Allow saving and retrieving checklists
    - _Requirements: 7.3, 7.7_

  - [ ]* 13.4 Write property test for requirements extraction
    - **Property 26: Document Requirements Extraction**
    - **Validates: Requirements 7.1**

  - [ ]* 13.5 Write property test for checklist structure
    - **Property 27: Checklist Structure Generation**
    - **Validates: Requirements 7.2**

  - [ ]* 13.6 Write property test for checklist state management
    - **Property 28: Checklist State Management**
    - **Validates: Requirements 7.3, 7.7**

  - [ ]* 13.7 Write property test for mandatory-optional distinction
    - **Property 29: Mandatory-Optional Document Distinction**
    - **Validates: Requirements 7.4**

  - [ ]* 13.8 Write property test for specification inclusion
    - **Property 30: Document Specification Inclusion**
    - **Validates: Requirements 7.5**

  - [ ]* 13.9 Write property test for readiness assessment
    - **Property 31: Readiness Assessment Generation**
    - **Validates: Requirements 7.6**

- [ ] 14. Implement fraud detection system
  - [ ] 14.1 Create fraud detection rules engine
    - Implement rule for unofficial payment requests
    - Implement rule for document format issues
    - Implement rule for suspicious contact information
    - Implement rule for urgency pressure tactics
    - Implement rule for template matching
    - Calculate fraud risk score from weighted indicators
    - _Requirements: 8.1, 8.2, 8.5, 8.6_

  - [ ] 14.2 Create official document templates database
    - Collect official government document formats
    - Store letterhead patterns, seal images, formatting rules
    - Include official contact information for verification
    - _Requirements: 8.4, 8.6_

  - [ ] 14.3 Implement fraud analysis service
    - Run fraud detection rules on analyzed documents
    - Generate fraud indicators with severity levels
    - Provide verification steps and official contacts
    - Generate fraud warnings with explanations
    - _Requirements: 8.1, 8.2, 8.3, 8.4, 8.5, 8.6, 8.7_

  - [ ]* 14.4 Write property test for fraud indicator detection
    - **Property 32: Fraud Indicator Detection**
    - **Validates: Requirements 8.1**

  - [ ]* 14.5 Write property test for fraud pattern warnings
    - **Property 33: Fraud Pattern Warning**
    - **Validates: Requirements 8.2**

  - [ ]* 14.6 Write property test for fraud explanations
    - **Property 34: Fraud Explanation Presence**
    - **Validates: Requirements 8.3**

  - [ ]* 14.7 Write property test for verification information
    - **Property 35: Verification Information Inclusion**
    - **Validates: Requirements 8.4**

  - [ ]* 14.8 Write property test for payment fraud warnings
    - **Property 36: High-Priority Payment Fraud Warning**
    - **Validates: Requirements 8.5**

  - [ ]* 14.9 Write property test for format verification
    - **Property 37: Government Document Format Verification**
    - **Validates: Requirements 8.6**

  - [ ]* 14.10 Write property test for verification guidance
    - **Property 38: Verification Guidance Provision**
    - **Validates: Requirements 8.7**

- [ ] 15. Implement action roadmap generator
  - [ ] 15.1 Create roadmap templates database
    - Define step-by-step templates for each document type
    - Include dependencies between steps
    - Add location information for government offices
    - Include tips and common mistakes
    - _Requirements: 9.1, 9.2, 9.3_

  - [ ] 15.2 Implement roadmap generation service
    - Match document to roadmap template
    - Customize steps based on risk assessment and deadlines
    - Prioritize steps by urgency and dependencies
    - Link steps to documentation checklist
    - Add deadline information to time-sensitive steps
    - Generate bilingual output (Hindi + English)
    - _Requirements: 9.1, 9.2, 9.3, 9.4, 9.5, 9.6, 9.8_

  - [ ] 15.3 Implement roadmap progress tracking
    - Create API endpoints for marking steps complete
    - Persist roadmap state in database
    - Calculate overall progress percentage
    - _Requirements: 9.7_

  - [ ]* 15.4 Write property test for numbered roadmap generation
    - **Property 39: Numbered Roadmap Generation**
    - **Validates: Requirements 9.1**

  - [ ]* 15.5 Write property test for step prioritization
    - **Property 40: Step Prioritization by Urgency**
    - **Validates: Requirements 9.2**

  - [ ]* 15.6 Write property test for location information
    - **Property 41: Location Information for Office Visits**
    - **Validates: Requirements 9.3**

  - [ ]* 15.7 Write property test for document references
    - **Property 42: Document Reference in Steps**
    - **Validates: Requirements 9.4**

  - [ ]* 15.8 Write property test for deadline display
    - **Property 43: Deadline Display in Steps**
    - **Validates: Requirements 9.5**

  - [ ]* 15.9 Write property test for path prioritization
    - **Property 44: Recommended Path Prioritization**
    - **Validates: Requirements 9.6**

  - [ ]* 15.10 Write property test for progress tracking
    - **Property 45: Roadmap Progress Tracking**
    - **Validates: Requirements 9.7**

- [ ] 16. Checkpoint - Ensure fraud detection and roadmap generation work
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 17. Implement user authentication and account management
  - [ ] 17.1 Create user database schema
    - Design users table with minimal required fields
    - Add user settings table for preferences
    - Create sessions table for authentication
    - _Requirements: 11.6, 11.8_

  - [ ] 17.2 Implement OTP-based authentication
    - Create OTP generation service
    - Implement OTP delivery via SMS/email
    - Add OTP validation with expiration (5 minutes)
    - Implement rate limiting (3 attempts, then lockout)
    - Create session management with JWT tokens
    - _Requirements: 11.8_

  - [ ]* 17.3 Write property test for OTP authentication
    - **Property 53: OTP-Based Authentication**
    - **Validates: Requirements 11.8**

  - [ ] 17.4 Implement user data management
    - Create API endpoint for data export (download all user data)
    - Create API endpoint for account deletion
    - Implement cascading deletion of user documents and analyses
    - _Requirements: 11.7_

  - [ ]* 17.5 Write property test for minimal registration
    - **Property 51: Minimal Registration Requirements**
    - **Validates: Requirements 11.6**

  - [ ]* 17.6 Write property test for data export and deletion
    - **Property 52: Data Export and Deletion**
    - **Validates: Requirements 11.7**

- [ ] 18. Implement data privacy and security features
  - [ ] 18.1 Implement document deletion service
    - Create scheduled job to permanently delete marked documents
    - Run deletion job every hour
    - Verify documents are unrecoverable after deletion
    - _Requirements: 11.3_

  - [ ]* 18.2 Write property test for document deletion
    - **Property 49: Document Deletion Compliance**
    - **Validates: Requirements 11.3**

  - [ ] 18.3 Implement data anonymization for ML training
    - Create anonymization service for removing PII
    - Strip names, addresses, phone numbers, IDs from training data
    - Hash or tokenize sensitive fields
    - _Requirements: 11.5_

  - [ ]* 18.4 Write property test for data anonymization
    - **Property 50: Data Anonymization for Training**
    - **Validates: Requirements 11.5**

- [ ] 19. Implement language and accessibility features
  - [ ] 19.1 Create language preference management
    - Add language field to user settings
    - Implement language switching API endpoint
    - Apply language preference to all outputs
    - _Requirements: 10.2, 10.3_

  - [ ]* 19.2 Write property test for language preference
    - **Property 46: Language Preference Application**
    - **Validates: Requirements 10.2, 10.3**

  - [ ] 19.3 Implement error message simplification
    - Create error message templates in simple language
    - Translate error messages to Hindi and English
    - Remove technical jargon from all user-facing errors
    - _Requirements: 10.8_

  - [ ]* 19.4 Write property test for non-technical errors
    - **Property 47: Non-Technical Error Messages**
    - **Validates: Requirements 10.8**

- [ ] 20. Implement offline capability and caching
  - [ ] 20.1 Implement offline document queue
    - Create client-side queue using IndexedDB
    - Store documents for upload when connectivity restored
    - Implement background sync for automatic processing
    - _Requirements: 12.1, 12.2_

  - [ ]* 20.2 Write property test for offline queuing
    - **Property 54: Offline Document Queuing**
    - **Validates: Requirements 12.1, 12.2**

  - [ ] 20.3 Implement analysis result caching
    - Cache analysis results in IndexedDB for offline access
    - Set cache expiration (7 days)
    - Implement cache invalidation on updates
    - _Requirements: 12.3_

  - [ ]* 20.4 Write property test for result caching
    - **Property 55: Analysis Result Caching**
    - **Validates: Requirements 12.3**

  - [ ] 20.5 Implement image optimization
    - Add client-side image compression before upload
    - Resize images to maximum dimensions (2048x2048)
    - Convert to optimized format (WebP with JPEG fallback)
    - _Requirements: 12.4_

  - [ ]* 20.6 Write property test for image optimization
    - **Property 56: Image Upload Optimization**
    - **Validates: Requirements 12.4**

  - [ ] 20.7 Implement API response compression
    - Enable gzip/brotli compression on API responses
    - Compress JSON payloads
    - Set appropriate compression levels
    - _Requirements: 12.7_

  - [ ]* 20.8 Write property test for data compression
    - **Property 57: Data Transfer Compression**
    - **Validates: Requirements 12.7**

- [ ] 21. Implement performance optimizations
  - [ ] 21.1 Add processing time monitoring
    - Instrument all processing stages with timing
    - Log processing times to monitoring system
    - Set up alerts for slow processing
    - _Requirements: 13.1, 13.2, 13.3_

  - [ ]* 21.2 Write property test for processing initiation
    - **Property 58: Processing Initiation Timeliness**
    - **Validates: Requirements 13.1**

  - [ ]* 21.3 Write property test for OCR processing time
    - **Property 59: OCR Processing Time Limit**
    - **Validates: Requirements 13.2**

  - [ ]* 21.4 Write property test for analysis processing time
    - **Property 60: Analysis Processing Time Limit**
    - **Validates: Requirements 13.3**

  - [ ] 21.5 Implement request queuing and load management
    - Create request queue with priority levels
    - Implement queue worker pool with auto-scaling
    - Provide estimated wait times to users
    - _Requirements: 13.4_

  - [ ]* 21.6 Write property test for request queuing
    - **Property 61: Request Queuing Under Load**
    - **Validates: Requirements 13.4**

  - [ ] 21.7 Implement automatic retry logic
    - Add retry mechanism with exponential backoff
    - Limit retries to 3 attempts
    - Log failures after max retries
    - Notify users of permanent failures
    - _Requirements: 13.5_

  - [ ]* 21.8 Write property test for automatic retry
    - **Property 62: Automatic Retry on Failure**
    - **Validates: Requirements 13.5**

- [ ] 22. Checkpoint - Ensure authentication, privacy, and performance features work
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 23. Implement feedback and improvement system
  - [ ] 23.1 Create feedback database schema
    - Design feedback table with rating and comments
    - Add feedback aggregation table for analytics
    - Create error reports table for critical issues
    - _Requirements: 14.1, 14.2, 14.5_

  - [ ] 23.2 Implement feedback collection service
    - Create API endpoint for submitting ratings
    - Create API endpoint for detailed feedback
    - Return acknowledgment responses
    - _Requirements: 14.1, 14.2, 14.3_

  - [ ]* 23.3 Write property test for feedback mechanism
    - **Property 63: Feedback Mechanism Availability**
    - **Validates: Requirements 14.1**

  - [ ]* 23.4 Write property test for detailed feedback
    - **Property 64: Detailed Feedback Submission**
    - **Validates: Requirements 14.2**

  - [ ]* 23.5 Write property test for feedback acknowledgment
    - **Property 65: Feedback Acknowledgment**
    - **Validates: Requirements 14.3**

  - [ ] 23.6 Implement critical error flagging
    - Add logic to flag critical errors for human review
    - Create admin dashboard for reviewing flagged cases
    - Send notifications for critical errors
    - _Requirements: 14.5_

  - [ ]* 23.7 Write property test for error flagging
    - **Property 66: Critical Error Flagging**
    - **Validates: Requirements 14.5**

  - [ ] 23.8 Implement periodic rating prompts
    - Create logic to trigger rating prompts based on usage
    - Track when users were last prompted
    - Limit prompt frequency (max once per week)
    - _Requirements: 14.6_

  - [ ]* 23.9 Write property test for rating prompts
    - **Property 67: Periodic Experience Rating Prompts**
    - **Validates: Requirements 14.6**

  - [ ] 23.10 Implement aggregate rating display
    - Calculate aggregate accuracy ratings from user feedback
    - Include aggregate ratings in analysis responses
    - Update ratings in real-time as feedback is received
    - _Requirements: 14.7_

  - [ ]* 23.11 Write property test for aggregate ratings
    - **Property 68: Aggregate Rating Display**
    - **Validates: Requirements 14.7**

- [ ] 24. Build frontend PWA
  - [ ] 24.1 Create document upload UI
    - Build file upload component with drag-and-drop
    - Add camera capture for mobile devices
    - Show upload progress indicator
    - Display supported formats and size limits
    - _Requirements: 1.1, 1.2, 1.5, 1.6_

  - [ ] 24.2 Create analysis results display UI
    - Build risk level display with color coding (green/yellow/red)
    - Create confidence score display with explanation
    - Build tabbed interface for Hindi/English simplified text
    - Highlight key deadlines and amounts
    - Display fraud warnings prominently
    - _Requirements: 2.1, 3.1, 3.7, 5.1, 5.7, 8.2_

  - [ ] 24.3 Create consequence timeline UI
    - Build visual timeline component
    - Create expandable sections for each time point
    - Display cost estimates clearly
    - Show "what happens if I do nothing" section
    - _Requirements: 4.1, 4.2, 4.4_

  - [ ] 24.4 Create action roadmap UI
    - Build numbered steps list with checkboxes
    - Create progress tracker visualization
    - Add expandable details for each step
    - Display documentation checklist
    - Show estimated costs summary
    - _Requirements: 9.1, 9.7_

  - [ ] 24.5 Create documentation checklist UI
    - Build checklist with mandatory/optional indicators
    - Add specifications display for each document
    - Show "where to obtain" information
    - Implement mark as complete functionality
    - _Requirements: 7.2, 7.3, 7.4, 7.5_

  - [ ] 24.6 Implement PWA features
    - Configure service worker for offline capability
    - Add web app manifest for installation
    - Implement offline mode indicator
    - Add background sync for queued operations
    - _Requirements: 12.1, 12.2, 12.5, 12.6_

  - [ ] 24.7 Implement accessibility features
    - Use large, clear buttons (minimum 44x44px touch targets)
    - Implement high contrast mode
    - Add text size adjustment (small/medium/large)
    - Use visual icons alongside text
    - Ensure keyboard navigation works
    - _Requirements: 10.1, 10.6, 10.7_

  - [ ] 24.8 Implement voice features (optional)
    - Add voice input using Web Speech API
    - Add voice output for reading text aloud
    - Implement voice navigation commands
    - _Requirements: 10.4, 10.5_

- [ ] 25. Integration and end-to-end testing
  - [ ]* 25.1 Write integration tests for complete pipeline
    - Test document upload → OCR → simplification → risk assessment → roadmap
    - Test error propagation and recovery
    - Test bilingual output at each stage
    - Verify data flows correctly through all components

  - [ ]* 25.2 Write end-to-end tests for user workflows
    - Test complete user journey from upload to action roadmap
    - Test offline mode and sync
    - Test authentication and session management
    - Test feedback submission

- [ ] 26. Final checkpoint - Complete system integration
  - Ensure all tests pass, ask the user if questions arise.
  - Verify all 68 correctness properties are tested
  - Run full test suite (unit + property + integration + e2e)
  - Perform manual testing with sample documents
  - Verify bilingual output quality
  - Test accessibility features
  - Verify performance meets requirements

## Notes

- Tasks marked with `*` are optional property-based tests that can be skipped for faster MVP
- Each task references specific requirements for traceability
- Checkpoints ensure incremental validation throughout development
- Property tests validate universal correctness properties with minimum 100 iterations each
- Unit tests validate specific examples, edge cases, and integration points
- The implementation uses TypeScript for type safety and better developer experience
- External services (LLM API, OCR) should have mock implementations for testing
- All user-facing text must be available in both Hindi and English
- Security and privacy features are implemented throughout, not as an afterthought
