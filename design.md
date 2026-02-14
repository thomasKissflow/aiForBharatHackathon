thi# Design Document: AI Health Companion MVP

## Overview

The AI Health Companion MVP is a voice-first, conversational healthcare guidance system built on AWS cloud infrastructure. The system employs an agentic AI architecture where specialized agents handle different aspects of health conversations—symptom collection, risk assessment, mental health support, and care navigation—while maintaining strict safety boundaries that avoid medical diagnosis or prescription recommendations.

The system is designed for hackathon MVP deployment with focus on core functionality: natural voice interaction, intelligent agent orchestration, real-time risk detection, and comprehensive administrative monitoring.

## Architecture

### Simplified MVP Architecture

```mermaid
graph TB
    subgraph "Mobile Web App"
        UI[Voice Interface]
        BUTTON[Talk Button]
    end
    
    subgraph "Single AWS Lambda"
        MAIN[Main Handler]
        SIMPLE_AI[Simple AI Logic]
        RISK[Basic Risk Detection]
    end
    
    subgraph "AWS AI Services"
        TRANS[Transcribe]
        POLLY[Polly TTS]
        BEDROCK[Bedrock LLM]
    end
    
    subgraph "Simple Storage"
        DYNAMO[DynamoDB Sessions]
    end
    
    UI --> MAIN
    MAIN --> TRANS
    MAIN --> POLLY
    MAIN --> BEDROCK
    MAIN --> DYNAMO
```

### Simplified AWS Services

**MVP Core Services (Only 4 services):**
- **Single AWS Lambda**: One function handling all logic (no complex orchestration)
- **AWS Transcribe**: Speech-to-text (essential for voice-first)
- **AWS Polly**: Text-to-speech (essential for voice-first)
- **AWS Bedrock**: LLM for conversation (or OpenAI API as alternative)
- **DynamoDB**: Simple session storage (optional - can start with in-memory)

**What we're removing for MVP:**
- Complex agent orchestration (single AI handler instead)
- API Gateway (direct Lambda function URLs)
- CloudWatch monitoring (basic logging only)
- Complex IAM roles (minimal permissions)
- Auto-scaling (start simple, scale later)

## Components and Interfaces

### 1. Simplified Voice Interface

**Purpose**: Handle speech input/output with basic interruption support.

**Key Interface:**
```typescript
interface SimpleVoiceInterface {
  startConversation(): Promise<void>
  processAudio(audioStream: AudioStream): Promise<string>
  speakResponse(text: string): Promise<void>
  stopSpeaking(): void
}
```

### 2. Single AI Handler (Replaces Complex Agent System)

**Purpose**: One function that handles all conversation logic with simple prompt engineering.

**Key Interface:**
```typescript
interface AIHandler {
  processConversation(input: ConversationInput): Promise<AIResponse>
  detectRiskLevel(userMessage: string): RiskLevel
  generateResponse(context: SimpleContext): Promise<string>
}

interface ConversationInput {
  userMessage: string
  sessionId?: string
  conversationHistory: string[]
}

interface AIResponse {
  responseText: string
  riskLevel: 'low' | 'medium' | 'high' | 'emergency'
  suggestedAction?: string
}
```

### 3. Basic Session Management

**Purpose**: Simple session tracking without complex context management.

```typescript
interface SimpleSessionManager {
  getSession(sessionId: string): Promise<SimpleSession>
  updateSession(sessionId: string, message: string, response: string): Promise<void>
}

interface SimpleSession {
  sessionId: string
  messages: ConversationMessage[]
  createdAt: Date
}

interface ConversationMessage {
  role: 'user' | 'assistant'
  content: string
  timestamp: Date
}
```

## Data Models

### Simplified Data Structures

```typescript
// Simple Session Storage
interface SimpleUserSession {
  sessionId: string
  phoneNumber?: string  // Optional for guest mode
  messages: ConversationMessage[]
  riskLevel: 'low' | 'medium' | 'high' | 'emergency'
  createdAt: Date
  lastActivity: Date
  ttl: number  // Auto-cleanup after 24 hours for MVP
}

interface ConversationMessage {
  role: 'user' | 'assistant'
  content: string
  timestamp: Date
  riskDetected?: boolean
}

// Basic Risk Keywords (Simple Rule-Based for MVP)
interface RiskKeywords {
  emergency: string[]  // "chest pain", "can't breathe", "suicide"
  high: string[]       // "severe pain", "bleeding", "dizzy"
  medium: string[]     // "worried", "pain", "sick"
}

// Simple Admin Metrics (Optional for MVP)
interface BasicMetrics {
  date: string
  totalSessions: number
  emergencyEscalations: number
  averageSessionLength: number
}
```

### Single DynamoDB Table Design (MVP)

**Sessions Table (Only table needed):**
- Partition Key: `sessionId`
- Attributes: `phoneNumber`, `messages`, `riskLevel`, `createdAt`, `lastActivity`, `ttl`
- TTL: Automatic cleanup after 24 hours (simple privacy compliance)

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

Before defining the correctness properties, I need to analyze the acceptance criteria from the requirements to determine which ones are testable as properties, examples, or edge cases.

### Property 1: Basic Voice Interaction
*For any* user voice input, the system should convert speech to text, process it through the AI handler, and convert the response back to speech.
**Validates: Requirements 1.1, 1.2, 1.6**

### Property 2: Simple Risk Detection
*For any* user message, the system should detect basic risk levels (low/medium/high/emergency) using keyword matching and provide appropriate responses.
**Validates: Requirements 5.1, 5.2**

### Property 3: Safety Constraints
*For any* user interaction, the system should never provide medical diagnoses, never recommend specific medications, and always include appropriate disclaimers.
**Validates: Requirements 4.1, 4.2, 4.3**

### Property 4: Session Continuity
*For any* conversation session, the system should maintain message history and allow users to continue conversations.
**Validates: Requirements 2.1, 2.3**

### Property 5: Emergency Escalation
*For any* emergency-level risk detection, the system should immediately provide emergency contact information and crisis resources.
**Validates: Requirements 5.2, 7.1**

### Property 6: Speech Interruption
*For any* ongoing AI speech output, user voice input should interrupt the AI and begin listening for new input.
**Validates: Requirements 1.5**

## Error Handling

### Simplified Error Handling for MVP

**Voice Processing Errors:**
- **Speech Recognition Fails**: Show "Please try speaking again" message
- **Text-to-Speech Fails**: Fall back to text display
- **Network Issues**: Cache last response, retry when connection restored

**AI Processing Errors:**
- **LLM Service Down**: Use pre-written safety responses: "I'm having technical difficulties. If this is an emergency, please call 911."
- **Risk Detection Fails**: Default to medium risk level and suggest consulting a healthcare provider

**Storage Errors:**
- **DynamoDB Unavailable**: Continue conversation in memory only (session lost on refresh)
- **Session Not Found**: Start new conversation with disclaimer

**Critical Safety Fallbacks:**
- **Any System Failure**: Always provide emergency contact information (911, crisis hotlines)
- **Cannot Process Input**: "I'm not able to help right now. If you're having a medical emergency, please call 911 immediately."

## Testing Strategy

### Simplified Testing Approach for MVP

**Focus on Core Functionality:**
- **Voice Interface**: Test speech-to-text and text-to-speech basic functionality
- **Risk Detection**: Test keyword-based risk level detection with known phrases
- **Safety Constraints**: Ensure no medical diagnoses or medication recommendations
- **Session Management**: Test basic conversation continuity

**Property-Based Testing (Minimal for MVP):**
- Use **fast-check** for JavaScript/TypeScript
- Focus on the 6 core properties identified above
- 50 iterations per test (reduced from 100 for faster development)
- Mock AWS services for testing

**Unit Testing Priority:**
- **Critical Safety Tests**: Test emergency escalation scenarios
- **Voice Processing**: Test basic speech conversion
- **Risk Keywords**: Test known high-risk phrases trigger appropriate responses
- **Error Handling**: Test fallback behaviors

**Manual Testing Focus:**
- **End-to-End Voice Flow**: Manually test complete voice conversations
- **Mobile Interface**: Test on actual mobile devices
- **Emergency Scenarios**: Manually verify emergency responses

### MVP Testing Shortcuts

**What we're NOT testing extensively (can add post-MVP):**
- Complex conversation flows
- Advanced error scenarios
- Performance under load
- Comprehensive security testing
- Advanced AWS integration edge cases

**Quick Validation Approach:**
- Test with 5-10 common health scenarios
- Verify emergency keywords trigger appropriate responses
- Ensure basic voice interaction works on mobile
- Confirm no medical advice is given in responses