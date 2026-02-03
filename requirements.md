# Requirements Document

## Introduction

This feature transforms the current manual PDF cropping workflow in Rankify into an AI-powered extraction pipeline using Google Gemini. The enhancement will automatically extract questions, answers, and metadata from PDF files while detecting diagrams and providing confidence scoring. The system maintains privacy, offline-first philosophy, and backward compatibility with existing ZIP/JSON workflows.

## Requirements

### Requirement 1

**User Story:** As a test creator, I want to upload a PDF and have AI automatically extract questions with metadata, so that I can quickly generate CBT tests without manual cropping.

#### Acceptance Criteria

1. WHEN a user uploads a PDF file THEN the system SHALL process it through Google Gemini API client-side
2. WHEN AI processing completes THEN the system SHALL generate structured JSON with questions, options, and metadata
3. WHEN extraction finishes THEN the system SHALL save results to IndexedDB for offline access
4. IF processing fails THEN the system SHALL provide clear error messages and retry options
5. WHEN AI extracts questions THEN the system SHALL assign confidence scores from 1-5 for each question

### Requirement 2

**User Story:** As a test creator, I want the AI to detect questions with diagrams and flag them, so that I can manually review and mark diagram-based questions that may need special handling.

#### Acceptance Criteria

1. WHEN AI processes a PDF THEN the system SHALL attempt to detect questions containing diagrams
2. WHEN a question potentially contains diagrams THEN the system SHALL set hasDiagram flag to true
3. WHEN confidence is low (≤2) THEN the system SHALL flag questions for manual review
4. WHEN generating JSON output THEN the system SHALL include hasDiagram field for each question
5. IF diagram detection is uncertain THEN the system SHALL default to flagging for manual review

### Requirement 3

**User Story:** As a test creator, I want to review and edit AI-extracted questions in a user-friendly interface, so that I can correct any errors and manually mark diagram questions before generating the test.

#### Acceptance Criteria

1. WHEN AI extraction completes THEN the system SHALL display a review interface with extracted questions
2. WHEN displaying questions THEN the system SHALL highlight low-confidence items visually
3. WHEN a question has hasDiagram flag THEN the system SHALL show a ⚠️ badge until user confirms
4. WHEN user edits question data THEN the system SHALL validate changes against JSON schema
5. WHEN user saves changes THEN the system SHALL update the stored JSON in IndexedDB
6. WHEN user toggles hasDiagram flag THEN the system SHALL update the question metadata accordingly

### Requirement 4

**User Story:** As a test creator, I want the enhanced test interface to support both AI-generated JSON and legacy ZIP files, so that I can use existing test data while benefiting from new AI features.

#### Acceptance Criteria

1. WHEN loading test data THEN the system SHALL support both AI JSON and legacy ZIP formats
2. WHEN rendering questions THEN the system SHALL support MathJax for mathematical expressions
3. WHEN displaying questions with diagrams THEN the system SHALL provide PDF page overlay viewer
4. WHEN using legacy ZIP files THEN the system SHALL maintain full backward compatibility
5. WHEN filtering questions THEN the system SHALL provide confidence level slider for AI-generated content

### Requirement 5

**User Story:** As a test creator, I want all AI processing to happen client-side with no server storage, so that my test data remains private and secure.

#### Acceptance Criteria

1. WHEN processing PDFs THEN the system SHALL perform all AI operations client-side only
2. WHEN storing data THEN the system SHALL use only IndexedDB for local persistence
3. WHEN using Gemini API THEN the system SHALL not send data to any third-party servers for storage
4. WHEN handling sensitive content THEN the system SHALL maintain privacy-first approach
5. IF network is unavailable THEN the system SHALL continue working with locally stored data

### Requirement 6

**User Story:** As a developer, I want the system to maintain compatibility with existing browsers and keep bundle size reasonable, so that users can access the application efficiently.

#### Acceptance Criteria

1. WHEN deploying the application THEN the system SHALL support Chrome, Firefox, and Edge browsers
2. WHEN bundling the application THEN the system SHALL keep total bundle size under 5MB
3. WHEN adding new dependencies THEN the system SHALL maintain MIT license compliance
4. WHEN implementing new features THEN the system SHALL not break existing functionality
5. WHEN users access the app THEN the system SHALL load efficiently on standard hardware

### Requirement 7

**User Story:** As a test creator, I want to migrate my existing ZIP-based tests to the new AI JSON format, so that I can benefit from enhanced features while preserving my existing work.

#### Acceptance Criteria

1. WHEN user has existing ZIP files THEN the system SHALL provide migration tool to convert to JSON format
2. WHEN migrating data THEN the system SHALL preserve all existing question and answer data
3. WHEN migration completes THEN the system SHALL validate converted JSON against current schema
4. IF migration fails THEN the system SHALL provide detailed error information and recovery options
5. WHEN using migrated data THEN the system SHALL function identically to newly created AI JSON