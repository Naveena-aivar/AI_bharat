# Requirements Document: Voice-First AI System for Rural India

## Introduction

This document specifies requirements for a voice-first AI system designed to help rural citizens in India access government welfare schemes and essential services through normal phone calls. The system addresses barriers such as lack of awareness, complex eligibility criteria, digital divide, and language barriers by providing a conversational Tamil-language interface accessible via any phone.

## Glossary

- **Voice_System**: The complete voice-first AI system that handles phone calls and provides scheme information
- **Telephony_Gateway**: The component that handles phone call connectivity (Exotel/Twilio)
- **Speech_Recognizer**: Amazon Transcribe service that converts Tamil speech to text
- **Speech_Synthesizer**: Amazon Polly service that converts text to Tamil speech
- **Intent_Detector**: The LLM-based component that identifies user intent from spoken input
- **Slot_Extractor**: The component that extracts known information from user utterances
- **Eligibility_Engine**: The rule-based deterministic engine that evaluates scheme eligibility
- **RAG_System**: Retrieval-Augmented Generation system that retrieves and explains scheme information
- **Conversation_Manager**: The component that maintains call state and orchestrates dialogue flow
- **SMS_Gateway**: The component that sends text message summaries via SNS
- **Scheme_Repository**: S3-based storage containing official government scheme documents
- **Call_State_Store**: DynamoDB database storing conversation state and history
- **User**: A rural citizen calling the system to inquire about schemes or services

## Requirements

### Requirement 1: Voice Call Handling

**User Story:** As a rural user, I want to dial a phone number and speak naturally in Tamil, so that I can access government scheme information without needing a smartphone or internet.

#### Acceptance Criteria

1. WHEN a user dials the system phone number, THE Telephony_Gateway SHALL establish a voice connection within 5 seconds
2. WHEN a voice connection is established, THE Voice_System SHALL greet the user in Tamil and prompt for their query
3. WHILE a call is active, THE Voice_System SHALL maintain the connection until the user ends the call or 5 minutes of silence occurs
4. WHEN a user speaks during a call, THE Speech_Recognizer SHALL convert Tamil speech to text with minimum 85% accuracy
5. WHEN the system responds, THE Speech_Synthesizer SHALL convert text to natural-sounding Tamil speech
6. IF the Speech_Recognizer fails to understand input, THEN THE Voice_System SHALL ask the user to repeat in simpler terms

### Requirement 2: Intent-Driven Conversation

**User Story:** As a rural user, I want to speak naturally about what I need, so that I don't have to navigate complex menus or answer rigid form questions.

#### Acceptance Criteria

1. WHEN a user speaks their query, THE Intent_Detector SHALL identify the primary intent (scheme eligibility, benefit inquiry, document requirements, or general information)
2. WHEN a user provides information in their utterance, THE Slot_Extractor SHALL extract all relevant details (age, education, occupation, location, etc.)
3. WHEN the system has extracted partial information, THE Conversation_Manager SHALL only ask for missing required details
4. WHEN a user provides information out of sequence, THE Voice_System SHALL accept it and adjust the conversation flow accordingly
5. THE Voice_System SHALL support conversational patterns including clarifications, corrections, and topic changes
6. WHEN a user's intent is ambiguous, THE Voice_System SHALL ask a clarifying question before proceeding

### Requirement 3: Scheme Eligibility Determination

**User Story:** As a rural user, I want to know if I'm eligible for government schemes, so that I can access benefits I'm entitled to without relying on middlemen.

#### Acceptance Criteria

1. WHEN the system has collected required information, THE Eligibility_Engine SHALL evaluate eligibility using deterministic rule-based logic
2. WHEN evaluating eligibility, THE Eligibility_Engine SHALL check all configured schemes (minimum 2-3 schemes for MVP)
3. WHEN a user is eligible for a scheme, THE Voice_System SHALL explain the scheme benefits in simple Tamil
4. WHEN a user is not eligible, THE Voice_System SHALL explain why and suggest alternative schemes if available
5. THE Eligibility_Engine SHALL produce auditable decisions with clear reasoning for each eligibility determination
6. WHERE a scheme has multiple eligibility criteria, THE Eligibility_Engine SHALL evaluate all criteria and report which are met and which are not

### Requirement 4: Scheme Information Retrieval

**User Story:** As a rural user, I want accurate information about government schemes, so that I can trust the system and make informed decisions.

#### Acceptance Criteria

1. WHEN the system needs to explain a scheme, THE RAG_System SHALL retrieve relevant information from official scheme documents in the Scheme_Repository
2. WHEN generating explanations, THE RAG_System SHALL only use retrieved document content and SHALL NOT generate information not present in source documents
3. THE Scheme_Repository SHALL store official government scheme documents with metadata including scheme name, category, and last updated date
4. WHEN a scheme document is updated, THE Voice_System SHALL use the latest version for all subsequent queries
5. WHEN explaining benefits, THE Voice_System SHALL provide information in simple, conversational Tamil appropriate for users with limited literacy
6. WHEN explaining required documents, THE Voice_System SHALL list each document clearly and explain where to obtain it

### Requirement 5: Tamil Language Support

**User Story:** As a Tamil-speaking rural user, I want to interact entirely in Tamil, so that language is not a barrier to accessing services.

#### Acceptance Criteria

1. THE Speech_Recognizer SHALL support Tamil language speech recognition with regional accent variations
2. THE Speech_Synthesizer SHALL generate natural-sounding Tamil speech with appropriate pronunciation and intonation
3. THE Voice_System SHALL use conversational Tamil vocabulary appropriate for rural users with varying literacy levels
4. WHEN technical terms or English acronyms are necessary, THE Voice_System SHALL explain them in simple Tamil
5. THE Voice_System SHALL avoid complex bureaucratic language and use everyday Tamil expressions
6. WHERE scheme names are in English, THE Voice_System SHALL provide Tamil transliterations or explanations

### Requirement 6: Call State Management

**User Story:** As a user having a conversation with the system, I want the system to remember what we've discussed, so that I don't have to repeat information.

#### Acceptance Criteria

1. WHEN a call begins, THE Conversation_Manager SHALL create a new session in the Call_State_Store
2. WHILE a call is active, THE Conversation_Manager SHALL store all extracted information (slots) in the session state
3. WHEN the user provides information, THE Conversation_Manager SHALL update the session state immediately
4. WHEN the user asks a follow-up question, THE Voice_System SHALL use previously collected information from the session
5. WHEN a call ends, THE Conversation_Manager SHALL persist the final session state for 30 days
6. IF a call is disconnected unexpectedly, THEN THE Voice_System SHALL preserve the session state for 10 minutes to allow resumption

### Requirement 7: SMS Summary Delivery

**User Story:** As a rural user, I want to receive a text message summary of my call, so that I can reference the information later or share it with family.

#### Acceptance Criteria

1. WHEN a call concludes with eligibility results, THE Voice_System SHALL ask the user if they want an SMS summary
2. WHEN a user requests an SMS summary, THE Voice_System SHALL ask for their mobile number
3. WHEN a valid mobile number is provided, THE SMS_Gateway SHALL send a summary within 30 seconds
4. THE SMS summary SHALL include: schemes the user is eligible for, key benefits, and required documents
5. THE SMS summary SHALL be in Tamil text and not exceed 3 messages (480 characters total)
6. IF SMS delivery fails, THEN THE Voice_System SHALL inform the user and offer to retry

### Requirement 8: MVP Scheme Coverage

**User Story:** As a hackathon evaluator, I want to see the system handle multiple real schemes, so that I can assess its practical viability.

#### Acceptance Criteria

1. THE Voice_System SHALL support complete eligibility logic for TNPSC exam eligibility
2. THE Voice_System SHALL support complete eligibility logic for at least one pension scheme (old age, widow, or disability)
3. THE Voice_System SHALL support complete eligibility logic for at least one additional scheme (education, agriculture, or employment)
4. WHERE a scheme is not fully implemented, THE Voice_System SHALL provide a mock demonstration with sample responses
5. THE Eligibility_Engine SHALL handle schemes with varying complexity (simple age-based to multi-criteria schemes)

### Requirement 9: Error Handling and Fallback

**User Story:** As a rural user with limited technical experience, I want the system to handle errors gracefully, so that I'm not confused or frustrated.

#### Acceptance Criteria

1. IF the Speech_Recognizer produces low-confidence transcription, THEN THE Voice_System SHALL ask the user to repeat more clearly
2. IF the Intent_Detector cannot determine user intent after 2 attempts, THEN THE Voice_System SHALL offer example questions
3. IF a technical error occurs (API failure, timeout), THEN THE Voice_System SHALL apologize in Tamil and suggest calling back
4. WHEN background noise interferes with recognition, THE Voice_System SHALL request the user move to a quieter location
5. IF the user asks about an unsupported scheme, THEN THE Voice_System SHALL acknowledge the limitation and suggest supported schemes
6. THE Voice_System SHALL log all errors with call session ID for debugging and system improvement

### Requirement 10: System Architecture and Integration

**User Story:** As a system architect, I want clear separation between components, so that the system is maintainable, testable, and extensible.

#### Acceptance Criteria

1. THE Eligibility_Engine SHALL operate independently from the LLM components and use only rule-based logic
2. THE RAG_System SHALL only be used for explanation generation and SHALL NOT influence eligibility decisions
3. WHEN telephony events occur (call start, DTMF input, call end), THE Telephony_Gateway SHALL trigger appropriate Lambda functions via API Gateway
4. THE Conversation_Manager SHALL orchestrate all components (speech recognition, intent detection, eligibility, RAG, speech synthesis) through well-defined interfaces
5. THE Voice_System SHALL use AWS services (Lambda, Transcribe, Polly, Bedrock, S3, DynamoDB, SNS) with proper IAM roles and permissions
6. WHERE external services are used (Exotel/Twilio, OpenAI), THE Voice_System SHALL handle service unavailability gracefully

### Requirement 11: Performance and Scalability

**User Story:** As a rural user in an area with poor connectivity, I want the system to respond quickly, so that I don't waste my limited phone credit waiting.

#### Acceptance Criteria

1. WHEN a user speaks, THE Voice_System SHALL begin processing within 1 second of speech completion
2. WHEN generating a response, THE Voice_System SHALL start speaking within 3 seconds of completing analysis
3. THE Voice_System SHALL support at least 10 concurrent calls without degradation
4. THE RAG_System SHALL retrieve relevant scheme documents within 2 seconds
5. THE Eligibility_Engine SHALL evaluate eligibility criteria within 500 milliseconds
6. WHEN system load is high, THE Voice_System SHALL queue calls rather than reject them

### Requirement 12: Data Privacy and Security

**User Story:** As a rural user sharing personal information, I want my data to be protected, so that my privacy is respected.

#### Acceptance Criteria

1. THE Voice_System SHALL not store audio recordings beyond the duration needed for transcription
2. THE Call_State_Store SHALL encrypt all personal information (name, age, phone number, location) at rest
3. WHEN transmitting data between components, THE Voice_System SHALL use encrypted connections (TLS)
4. THE Voice_System SHALL not share user data with third parties without explicit consent
5. WHEN a user requests, THE Voice_System SHALL delete their call history and personal information within 7 days
6. THE Voice_System SHALL comply with Indian data protection regulations and guidelines
