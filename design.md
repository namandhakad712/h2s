# Design Document

## Overview

The AI-powered PDF extraction feature transforms Rankify's manual PDF cropping workflow into an intelligent, automated system using Google Gemini. The design maintains the existing Vue.js/Nuxt.js architecture while adding new AI processing capabilities that work entirely client-side to preserve privacy and offline functionality.

The system introduces three main components: an AI Extractor for processing PDFs, a Review Interface for manual verification and editing, and an enhanced Test Interface that supports both AI-generated JSON and legacy ZIP formats. All processing happens in the browser using the Gemini API, with results stored locally in IndexedDB.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    A[PDF Upload] --> B[AI Extractor Module]
    B --> C[Gemini API Client]
    C --> D[Question Extraction]
    D --> E[Diagram Detection]
    E --> F[Confidence Scoring]
    F --> G[JSON Generation]
    G --> H[IndexedDB Storage]
    H --> I[Review Interface]
    I --> J[Manual Editing]
    J --> K[Schema Validation]
    K --> L[Enhanced Test Interface]
    L --> M[MathJax Rendering]
    L --> N[PDF Overlay Viewer]
    
    O[Legacy ZIP Files] --> L
    P[Migration Tool] --> O
```

### Component Architecture

The system extends the existing Rankify architecture with new AI-focused components:

- **AIExtractor.vue**: Main AI processing component
- **ReviewInterface.vue**: Question review and editing interface  
- **EnhancedTestInterface.vue**: Updated test interface with AI support
- **GeminiAPIClient.js**: Client-side Gemini API integration
- **JSONValidator.js**: Schema validation utilities
- **MigrationTool.js**: Legacy ZIP to JSON converter

### Data Flow

1. **Input Phase**: User uploads PDF → AI Extractor processes file
2. **Processing Phase**: Gemini API extracts questions → Confidence scoring → Diagram detection
3. **Storage Phase**: Structured JSON saved to IndexedDB
4. **Review Phase**: User reviews/edits in Review Interface → Validation → Updated storage
5. **Test Phase**: Enhanced Test Interface loads JSON → Renders with MathJax → Supports PDF overlay

## Components and Interfaces

### AI Extractor Module (`apps/shared/app/components/AIExtractor.vue`)

**Purpose**: Orchestrates the AI-powered PDF processing workflow

**Key Features**:
- PDF file upload and validation
- Progress tracking with detailed status updates
- Error handling and retry mechanisms
- Integration with Gemini API client
- Results persistence to IndexedDB

**Interface**:
```typescript
interface AIExtractorProps {
  onExtractionComplete: (result: AIExtractionResult) => void
  onError: (error: AIExtractionError) => void
}

interface AIExtractionResult {
  questions: AIExtractedQuestion[]
  metadata: ExtractionMetadata
  confidence: number
  processingTime: number
}
```

### Gemini API Client (`apps/shared/app/utils/geminiAPI.js`)

**Purpose**: Handles all communication with Google Gemini API

**Key Features**:
- Client-side API key management
- PDF text extraction and processing
- Structured question parsing
- Diagram detection algorithms
- Rate limiting and error handling

**Interface**:
```typescript
interface GeminiAPIClient {
  extractQuestions(pdfBuffer: ArrayBuffer): Promise<AIExtractionResult>
  detectDiagrams(questionText: string, context: string): Promise<boolean>
  calculateConfidence(extraction: any): number
}
```

### Review Interface (`apps/shared/app/components/ReviewInterface.vue`)

**Purpose**: Provides comprehensive editing capabilities for AI-extracted questions

**Key Features**:
- Side-by-side question editing
- Confidence-based highlighting
- Diagram flag toggle controls
- Real-time validation feedback
- Batch editing operations

**Interface**:
```typescript
interface ReviewInterfaceProps {
  extractedData: AIExtractionResult
  onSave: (editedData: EditedExtractionResult) => void
  onValidationError: (errors: ValidationError[]) => void
}
```

### Enhanced Test Interface (`apps/shared/app/components/EnhancedTestInterface.vue`)

**Purpose**: Renders tests from both AI JSON and legacy ZIP formats

**Key Features**:
- Dual format support (AI JSON + legacy ZIP)
- MathJax mathematical expression rendering
- PDF page overlay viewer for diagram questions
- Confidence filtering controls
- Backward compatibility layer

**Interface**:
```typescript
interface EnhancedTestInterfaceProps {
  testData: AIGeneratedTest | LegacyZipTest
  showConfidenceFilter: boolean
  enablePDFOverlay: boolean
}
```

## Data Models

### AI Extracted Question Schema

```typescript
interface AIExtractedQuestion {
  id: number
  text: string
  type: 'MCQ' | 'MSQ' | 'NAT' | 'MSM' | 'Diagram'
  options: string[]
  correctAnswer: string | string[] | null
  subject: string
  section: string
  pageNumber: number
  questionNumber: number
  confidence: number // 1-5 scale
  hasDiagram: boolean
  extractionMetadata: {
    processingTime: number
    geminiModel: string
    apiVersion: string
  }
}
```

### Enhanced JSON Output Schema

```typescript
interface AIGeneratedTestOutput extends JsonOutput {
  generatedBy: 'aiExtractorPage'
  aiMetadata: {
    geminiModel: string
    processingDate: string
    totalConfidence: number
    diagramQuestionsCount: number
    manualReviewRequired: boolean
  }
  questions: AIExtractedQuestion[]
  pdfMetadata: {
    fileName: string
    fileHash: string
    pageCount: number
    extractedText: string
  }
  // Maintain compatibility with existing schema
  testConfig: TestInterfaceJsonOutput['testConfig']
  pdfCropperData?: CropperOutputData // For migration compatibility
}
```

### Confidence Scoring Model

```typescript
interface ConfidenceMetrics {
  textClarity: number // 1-5: OCR text quality
  structureRecognition: number // 1-5: Question format detection
  optionsParsing: number // 1-5: Answer options extraction
  diagramDetection: number // 1-5: Diagram presence confidence
  overall: number // Weighted average of above
}
```

## Error Handling

### Error Categories

1. **API Errors**: Gemini API failures, rate limiting, authentication issues
2. **Processing Errors**: PDF parsing failures, text extraction issues
3. **Validation Errors**: Schema validation failures, data integrity issues
4. **Storage Errors**: IndexedDB failures, quota exceeded errors

### Error Recovery Strategies

- **Retry Logic**: Exponential backoff for API failures
- **Fallback Processing**: Degraded mode for partial extractions
- **User Intervention**: Manual correction prompts for critical failures
- **Data Recovery**: Automatic backup and restore mechanisms

### Error Handling Implementation

```typescript
interface ErrorHandler {
  handleAPIError(error: GeminiAPIError): Promise<RecoveryAction>
  handleProcessingError(error: ProcessingError): Promise<RecoveryAction>
  handleValidationError(errors: ValidationError[]): Promise<RecoveryAction>
  handleStorageError(error: StorageError): Promise<RecoveryAction>
}
```

## Testing Strategy

### Unit Testing

- **AI Extractor**: Mock Gemini API responses, test error scenarios
- **Review Interface**: Component interaction testing, validation logic
- **JSON Validator**: Schema compliance testing, edge case handling
- **Migration Tool**: Legacy format conversion accuracy

### Integration Testing

- **End-to-End Workflow**: PDF upload → AI processing → Review → Test interface
- **Backward Compatibility**: Legacy ZIP file support verification
- **Cross-Browser Testing**: Chrome, Firefox, Edge compatibility
- **Performance Testing**: Large PDF processing, memory usage monitoring

### Test Data Strategy

- **Sample PDFs**: Various question formats, diagram types, quality levels
- **Mock API Responses**: Simulated Gemini outputs for consistent testing
- **Legacy Test Data**: Existing ZIP files for migration testing
- **Edge Cases**: Corrupted PDFs, unusual formats, network failures

### Testing Implementation

```typescript
// Test utilities
interface TestDataGenerator {
  generateMockPDF(questionCount: number, hasDiagrams: boolean): ArrayBuffer
  generateMockGeminiResponse(questions: any[]): GeminiAPIResponse
  generateLegacyZipData(): LegacyZipFormat
}

// Test scenarios
describe('AI Extraction Workflow', () => {
  test('processes standard MCQ PDF correctly')
  test('detects diagram questions accurately')
  test('handles API failures gracefully')
  test('maintains backward compatibility')
})
```

### Performance Benchmarks

- **Processing Speed**: <30 seconds for 50-question PDF
- **Memory Usage**: <100MB peak during processing
- **Bundle Size**: <5MB total application size
- **Accuracy Targets**: >90% question extraction accuracy, >85% diagram detection accuracy

## Security and Privacy

### Client-Side Processing

All AI processing occurs entirely in the browser to maintain privacy:
- PDF content never leaves the user's device except for Gemini API calls
- No server-side storage of sensitive test content
- API keys managed securely in browser storage
- Optional offline mode for complete privacy

### Data Protection

- **Local Storage**: IndexedDB encryption for sensitive data
- **API Security**: Secure Gemini API key handling
- **Content Sanitization**: XSS prevention in extracted content
- **Access Control**: No unauthorized data access or transmission

## Migration and Compatibility

### Legacy Support Strategy

The system maintains full backward compatibility while providing migration paths:

1. **Dual Format Support**: Test interface handles both AI JSON and legacy ZIP
2. **Migration Tool**: Converts existing ZIP files to new AI JSON format
3. **Feature Parity**: All existing functionality preserved in new format
4. **Gradual Transition**: Users can migrate at their own pace

### Migration Implementation

```typescript
interface MigrationTool {
  convertZipToJSON(zipData: LegacyZipFormat): Promise<AIGeneratedTestOutput>
  validateMigration(original: LegacyZipFormat, converted: AIGeneratedTestOutput): boolean
  batchMigrate(zipFiles: LegacyZipFormat[]): Promise<MigrationResult[]>
}
```

This design ensures a smooth transition from manual PDF cropping to AI-powered extraction while maintaining the privacy, performance, and compatibility requirements of the Rankify platform.