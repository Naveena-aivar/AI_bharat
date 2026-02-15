# Design Document: Voice-First AI System for Rural India

## Overview

The Voice-First AI System is a telephony-based conversational AI platform that enables rural citizens in India to access government welfare schemes through natural Tamil-language voice interactions. The system is designed around three core principles:

1. **Voice-First Accessibility**: No smartphone, internet, or literacy required - works on any phone
2. **Conversational Intelligence**: Intent-driven dialogue that adapts to natural speech patterns
3. **Trustworthy Decisions**: Deterministic rule-based eligibility with RAG-based explanations

The architecture separates concerns between deterministic eligibility logic (auditable, explainable) and LLM-based natural language understanding and generation (flexible, conversational). This ensures that critical decisions about scheme eligibility are transparent and verifiable while maintaining a natural user experience.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    User[Rural User] -->|Phone Call| Telephony[Telephony Gateway<br/>Exotel/Twilio]
    Telephony -->|Webhook| APIGW[API Gateway]
    APIGW --> Lambda[Lambda Functions]
    
    Lambda --> Transcribe[Amazon Transcribe<br/>Tamil STT]
    Lambda --> Polly[Amazon Polly<br/>Tamil TTS]
    Lambda --> Intent[Intent Detector<br/>Bedrock/OpenAI]
    Lambda --> Eligibility[Eligibility Engine<br/>Rule-Based]
    Lambda --> RAG[RAG System<br/>Bedrock + Embeddings]
    
    Lambda --> DynamoDB[(DynamoDB<br/>Call State)]
    RAG --> S3[(S3<br/>Scheme Docs)]
    Lambda --> SNS[SNS<br/>SMS Gateway]
    
    SNS -->|SMS| User
```

### Component Responsibilities

**Telephony Gateway (Exotel/Twilio)**
- Handles incoming phone calls and establishes voice connections
- Streams audio to/from the system
- Triggers webhooks for call events (start, end, DTMF)
- Manages call state (active, on-hold, ended)

**API Gateway + Lambda Orchestration**
- Receives webhooks from telephony gateway
- Routes requests to appropriate Lambda functions
- Manages authentication and rate limiting
- Handles CORS and request validation

**Speech Recognizer (Amazon Transcribe)**
- Converts Tamil speech audio to text in real-time
- Handles regional accent variations
- Provides confidence scores for transcriptions
- Supports streaming transcription for low latency

**Speech Synthesizer (Amazon Polly)**
- Converts Tamil text responses to natural speech
- Uses neural TTS for natural intonation
- Supports SSML for pronunciation control
- Generates audio in telephony-compatible format (8kHz μ-law)

**Intent Detector**
- Analyzes user utterances to identify intent (eligibility check, benefit inquiry, document question, general info)
- Uses LLM (Bedrock Claude or OpenAI GPT) with few-shot prompting
- Returns structured intent with confidence score
- Handles multi-intent utterances

**Slot Extractor**
- Extracts structured information from user utterances (age, education, occupation, location, etc.)
- Uses LLM with structured output formatting
- Validates extracted values against expected types
- Handles implicit information and context

**Eligibility Engine**
- Evaluates scheme eligibility using deterministic rule-based logic
- Loads scheme rules from configuration (JSON/YAML)
- Produces auditable decisions with reasoning
- Supports complex multi-criteria evaluation
- No LLM involvement - purely rule-based

**RAG System**
- Retrieves relevant scheme information from document store
- Embeds user queries using Amazon Bedrock Titan Embeddings
- Performs vector similarity search against embedded documents
- Generates explanations using LLM with retrieved context
- Ensures responses are grounded in source documents

**Conversation Manager**
- Maintains call session state in DynamoDB
- Orchestrates dialogue flow based on intent and collected slots
- Determines next question or action
- Handles context switching and clarifications
- Manages conversation history

**SMS Gateway (SNS)**
- Sends SMS summaries to user phone numbers
- Formats messages in Tamil within SMS length limits
- Handles delivery status and retries
- Logs delivery for audit trail

**Scheme Repository (S3)**
- Stores official government scheme documents (PDF, text)
- Organizes documents by scheme category
- Maintains document metadata (version, last updated)
- Supports versioning for document updates

**Call State Store (DynamoDB)**
- Stores active call sessions with TTL
- Persists conversation history and extracted slots
- Enables call resumption after disconnection
- Provides audit trail for compliance

## Components and Interfaces

### Conversation Manager

The Conversation Manager is the central orchestrator that maintains dialogue state and coordinates all other components.

**State Machine:**
```
GREETING → INTENT_DETECTION → SLOT_COLLECTION → ELIGIBILITY_CHECK → EXPLANATION → SMS_OFFER → FAREWELL
```

**Data Structures:**

```python
class CallSession:
    session_id: str
    phone_number: str
    start_time: datetime
    state: ConversationState
    intent: Optional[Intent]
    slots: Dict[str, Any]
    eligible_schemes: List[str]
    conversation_history: List[Turn]
    
class ConversationState(Enum):
    GREETING = "greeting"
    INTENT_DETECTION = "intent_detection"
    SLOT_COLLECTION = "slot_collection"
    ELIGIBILITY_CHECK = "eligibility_check"
    EXPLANATION = "explanation"
    SMS_OFFER = "sms_offer"
    FAREWELL = "farewell"
    
class Intent(Enum):
    SCHEME_ELIGIBILITY = "scheme_eligibility"
    BENEFIT_INQUIRY = "benefit_inquiry"
    DOCUMENT_REQUIREMENTS = "document_requirements"
    GENERAL_INFO = "general_info"
    
class Turn:
    user_utterance: str
    system_response: str
    timestamp: datetime
    intent: Optional[Intent]
    slots_extracted: Dict[str, Any]
```

**Interface:**

```python
class ConversationManager:
    def start_call(self, phone_number: str) -> CallSession:
        """Initialize new call session"""
        
    def process_utterance(self, session_id: str, utterance: str) -> str:
        """Process user utterance and generate response"""
        
    def get_session(self, session_id: str) -> CallSession:
        """Retrieve call session state"""
        
    def end_call(self, session_id: str) -> None:
        """Finalize and persist call session"""
        
    def resume_call(self, session_id: str) -> CallSession:
        """Resume disconnected call"""
```

### Intent Detector

**Interface:**

```python
class IntentResult:
    intent: Intent
    confidence: float
    entities: Dict[str, Any]
    
class IntentDetector:
    def detect_intent(self, utterance: str, context: Dict[str, Any]) -> IntentResult:
        """Detect user intent from utterance with conversation context"""
```

**Implementation Approach:**
- Use LLM with few-shot prompting
- Provide conversation context for disambiguation
- Return structured JSON output
- Include confidence threshold (minimum 0.7)

**Example Prompt Template:**
```
You are analyzing Tamil user utterances to detect intent. 

Context: {conversation_history}
User said: "{utterance}"

Identify the primary intent:
- scheme_eligibility: User wants to know if they qualify for a scheme
- benefit_inquiry: User wants to know what benefits a scheme provides
- document_requirements: User wants to know what documents are needed
- general_info: User has a general question

Return JSON: {"intent": "...", "confidence": 0.0-1.0, "entities": {...}}
```

### Slot Extractor

**Interface:**

```python
class SlotExtractionResult:
    slots: Dict[str, Any]
    confidence: Dict[str, float]
    missing_required: List[str]
    
class SlotExtractor:
    def extract_slots(self, utterance: str, required_slots: List[str], 
                     existing_slots: Dict[str, Any]) -> SlotExtractionResult:
        """Extract slot values from utterance"""
```

**Supported Slots:**
- age: int (0-120)
- education: enum (no_formal, primary, secondary, higher_secondary, graduate, postgraduate)
- occupation: enum (farmer, laborer, unemployed, self_employed, government, private)
- income: int (annual income in rupees)
- location: str (district/taluk)
- gender: enum (male, female, other)
- caste: enum (general, obc, sc, st)
- disability: bool
- marital_status: enum (single, married, widowed, divorced)

**Validation Rules:**
- Age must be positive integer
- Income must be non-negative
- Location must match known districts
- Enum values must match predefined options

### Eligibility Engine

**Interface:**

```python
class EligibilityResult:
    scheme_id: str
    eligible: bool
    criteria_met: Dict[str, bool]
    reasoning: str
    
class EligibilityEngine:
    def evaluate_eligibility(self, slots: Dict[str, Any], 
                            scheme_id: str) -> EligibilityResult:
        """Evaluate eligibility for a specific scheme"""
        
    def evaluate_all_schemes(self, slots: Dict[str, Any]) -> List[EligibilityResult]:
        """Evaluate eligibility across all configured schemes"""
        
    def load_scheme_rules(self, scheme_config_path: str) -> None:
        """Load scheme eligibility rules from configuration"""
```

**Rule Configuration Format:**

```json
{
  "scheme_id": "tn_old_age_pension",
  "name": "Tamil Nadu Old Age Pension",
  "criteria": [
    {
      "field": "age",
      "operator": ">=",
      "value": 60,
      "description": "Must be 60 years or older"
    },
    {
      "field": "income",
      "operator": "<=",
      "value": 24000,
      "description": "Annual family income must not exceed ₹24,000"
    }
  ],
  "logic": "AND"
}
```

**Evaluation Algorithm:**
1. Load scheme rules from configuration
2. For each criterion, evaluate against user slots
3. Combine results using specified logic (AND/OR)
4. Generate human-readable reasoning
5. Return structured result with pass/fail for each criterion

### RAG System

**Interface:**

```python
class RAGResult:
    answer: str
    source_documents: List[str]
    confidence: float
    
class RAGSystem:
    def retrieve_and_generate(self, query: str, scheme_id: str) -> RAGResult:
        """Retrieve relevant documents and generate answer"""
        
    def embed_documents(self, scheme_id: str, documents: List[str]) -> None:
        """Embed and index scheme documents"""
        
    def update_scheme_documents(self, scheme_id: str, document_path: str) -> None:
        """Update documents for a scheme"""
```

**Implementation Approach:**

1. **Document Preparation:**
   - Extract text from PDF scheme documents
   - Chunk documents into semantic segments (500-1000 tokens)
   - Generate embeddings using Amazon Bedrock Titan Embeddings
   - Store embeddings in vector database (DynamoDB with vector search or OpenSearch)

2. **Retrieval:**
   - Embed user query
   - Perform vector similarity search
   - Retrieve top-k most relevant chunks (k=3-5)
   - Filter by scheme_id if specified

3. **Generation:**
   - Construct prompt with retrieved context
   - Use LLM (Bedrock Claude) to generate answer
   - Constrain response to only use provided context
   - Format response in simple Tamil

**Prompt Template:**
```
You are explaining government schemes to rural Tamil users. Use only the information provided below.

Context from official documents:
{retrieved_chunks}

User question: {query}

Provide a clear, simple explanation in Tamil. Use everyday language. If the information is not in the context, say you don't have that information.
```

### Speech Processing

**Transcribe Integration:**

```python
class SpeechRecognizer:
    def transcribe_audio(self, audio_stream: bytes, language: str = "ta-IN") -> str:
        """Transcribe Tamil audio to text"""
        
    def transcribe_streaming(self, audio_stream: Iterator[bytes]) -> Iterator[str]:
        """Stream transcription for real-time processing"""
```

**Polly Integration:**

```python
class SpeechSynthesizer:
    def synthesize_speech(self, text: str, voice: str = "Aditi") -> bytes:
        """Convert Tamil text to speech audio"""
        
    def synthesize_ssml(self, ssml: str) -> bytes:
        """Convert SSML to speech for pronunciation control"""
```

**Audio Format Handling:**
- Input: 8kHz μ-law (telephony standard)
- Processing: Convert to 16kHz PCM for Transcribe
- Output: Convert Polly output to 8kHz μ-law for telephony

### SMS Gateway

**Interface:**

```python
class SMSSummary:
    eligible_schemes: List[str]
    benefits: List[str]
    required_documents: List[str]
    
class SMSGateway:
    def send_summary(self, phone_number: str, summary: SMSSummary) -> bool:
        """Send SMS summary to user"""
        
    def format_summary(self, summary: SMSSummary) -> str:
        """Format summary within SMS length limits"""
```

**SMS Formatting Rules:**
- Maximum 3 SMS messages (480 characters total)
- Use Tamil text (Unicode)
- Prioritize: scheme names → key benefits → documents
- Use abbreviations if needed to fit length
- Include helpline number at end

## Data Models

### Call Session Schema (DynamoDB)

```python
{
  "session_id": "uuid",  # Partition key
  "phone_number": "string",
  "start_time": "timestamp",
  "end_time": "timestamp",
  "ttl": "number",  # Auto-delete after 30 days
  "state": "string",  # Current conversation state
  "intent": "string",
  "slots": {
    "age": "number",
    "education": "string",
    "occupation": "string",
    "income": "number",
    "location": "string",
    # ... other slots
  },
  "eligible_schemes": ["string"],
  "conversation_history": [
    {
      "timestamp": "timestamp",
      "user_utterance": "string",
      "system_response": "string",
      "intent": "string",
      "slots_extracted": {}
    }
  ],
  "sms_sent": "boolean",
  "sms_phone": "string"
}
```

### Scheme Configuration Schema

```python
{
  "scheme_id": "string",
  "name": "string",
  "name_tamil": "string",
  "category": "string",  # pension, education, agriculture, employment
  "description": "string",
  "description_tamil": "string",
  "eligibility_criteria": [
    {
      "field": "string",
      "operator": "string",  # >=, <=, ==, !=, in, not_in
      "value": "any",
      "description": "string",
      "description_tamil": "string"
    }
  ],
  "logic": "string",  # AND, OR
  "benefits": ["string"],
  "benefits_tamil": ["string"],
  "required_documents": ["string"],
  "required_documents_tamil": ["string"],
  "application_process": "string",
  "application_process_tamil": "string",
  "helpline": "string",
  "website": "string",
  "document_path": "string"  # S3 path to official document
}
```

### Vector Embedding Schema (for RAG)

```python
{
  "embedding_id": "uuid",
  "scheme_id": "string",
  "chunk_text": "string",
  "chunk_text_tamil": "string",
  "embedding_vector": [float],  # 1536 dimensions for Titan
  "metadata": {
    "document_name": "string",
    "page_number": "number",
    "section": "string"
  }
}
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*


### Voice Call Handling Properties

Property 1: Connection establishment timing
*For any* incoming call, the telephony gateway should establish a voice connection within 5 seconds of the dial event.
**Validates: Requirements 1.1**

Property 2: Greeting delivery
*For any* established voice connection, the system should send a Tamil greeting and prompt before accepting user input.
**Validates: Requirements 1.2**

Property 3: Connection persistence
*For any* active call, the connection should remain open until either the user explicitly ends the call or 5 minutes of continuous silence occurs.
**Validates: Requirements 1.3**

Property 4: Speech recognition accuracy
*For any* corpus of Tamil speech samples, the speech recognizer should achieve minimum 85% transcription accuracy.
**Validates: Requirements 1.4**

Property 5: Recognition failure recovery
*For any* transcription with confidence below threshold, the system should prompt the user to repeat their input.
**Validates: Requirements 1.6**

### Conversational Intelligence Properties

Property 6: Intent detection completeness
*For any* user utterance, the intent detector should identify one of the four primary intents (scheme_eligibility, benefit_inquiry, document_requirements, general_info) with confidence score.
**Validates: Requirements 2.1**

Property 7: Slot extraction completeness
*For any* utterance containing slot values, the slot extractor should extract all present slot values that match the schema.
**Validates: Requirements 2.2**

Property 8: Minimal questioning
*For any* conversation state with partial slots, the system should only ask for slots that are required but not yet collected.
**Validates: Requirements 2.3**

Property 9: Flexible information ordering
*For any* sequence of slot values provided in any order, the system should accept and store all values regardless of the order they were provided.
**Validates: Requirements 2.4**

Property 10: Ambiguity handling
*For any* utterance where intent confidence is below threshold, the system should ask a clarifying question before proceeding with eligibility evaluation.
**Validates: Requirements 2.6**

### Eligibility Determination Properties

Property 11: Deterministic eligibility
*For any* set of user slots and scheme ID, evaluating eligibility multiple times should always produce the same result (eligible/not eligible).
**Validates: Requirements 3.1**

Property 12: Complete scheme evaluation
*For any* set of user slots, the eligibility engine should evaluate all configured schemes and return results for each.
**Validates: Requirements 3.2**

Property 13: Ineligibility explanation
*For any* eligibility evaluation that results in "not eligible", the response should include reasoning and suggest alternative schemes if any exist.
**Validates: Requirements 3.4**

Property 14: Auditable decisions
*For any* eligibility evaluation, the result should include which criteria were evaluated and whether each criterion was met or not met.
**Validates: Requirements 3.5**

Property 15: Complete criteria evaluation
*For any* scheme with multiple criteria, the eligibility result should report the pass/fail status of every criterion.
**Validates: Requirements 3.6**

### RAG and Information Retrieval Properties

Property 16: Document source verification
*For any* scheme explanation request, all retrieved documents should come from the configured Scheme_Repository for that scheme.
**Validates: Requirements 4.1**

Property 17: Metadata completeness
*For any* document stored in the Scheme_Repository, it should have all required metadata fields (scheme_id, name, category, last_updated).
**Validates: Requirements 4.3**

Property 18: Version currency
*For any* scheme with an updated document, all subsequent queries should retrieve information from the latest version, not previous versions.
**Validates: Requirements 4.4**

Property 19: Document listing completeness
*For any* scheme, when explaining required documents, the response should mention all documents listed in the scheme configuration.
**Validates: Requirements 4.6**

### Language Support Properties

Property 20: Technical term explanation
*For any* response containing technical terms or English acronyms, the response should include a Tamil explanation of each term.
**Validates: Requirements 5.4**

Property 21: English name transliteration
*For any* scheme with an English name, the system should provide a Tamil transliteration or explanation when mentioning the scheme.
**Validates: Requirements 5.6**

### Session Management Properties

Property 22: Session creation
*For any* new call, the conversation manager should create a new session record in the Call_State_Store with a unique session_id.
**Validates: Requirements 6.1**

Property 23: Slot persistence
*For any* slot extracted during a call, the slot and its value should be stored in the session state immediately.
**Validates: Requirements 6.2**

Property 24: Immediate state updates
*For any* user utterance that provides new information, the session state should be updated synchronously before generating the next response.
**Validates: Requirements 6.3**

Property 25: Context utilization
*For any* follow-up question in a conversation, the system should use previously collected slot values and not re-ask for information already provided.
**Validates: Requirements 6.4**

Property 26: Session retention
*For any* completed call, the session record should remain in the Call_State_Store for at least 30 days.
**Validates: Requirements 6.5**

Property 27: Disconnection recovery
*For any* unexpectedly disconnected call, the session state should be preserved for at least 10 minutes to allow call resumption.
**Validates: Requirements 6.6**

### SMS Delivery Properties

Property 28: SMS offer
*For any* call that concludes with eligibility results, the system should ask the user if they want an SMS summary.
**Validates: Requirements 7.1**

Property 29: Phone number request
*For any* user who accepts the SMS offer, the system should request their mobile phone number.
**Validates: Requirements 7.2**

Property 30: SMS delivery timing
*For any* valid mobile number provided, the SMS should be sent within 30 seconds of number confirmation.
**Validates: Requirements 7.3**

Property 31: SMS content completeness
*For any* SMS summary, it should include all eligible schemes, key benefits for each scheme, and required documents.
**Validates: Requirements 7.4**

Property 32: SMS format constraints
*For any* SMS summary, the text should be in Tamil and the total length should not exceed 480 characters (3 SMS messages).
**Validates: Requirements 7.5**

Property 33: SMS failure handling
*For any* SMS delivery failure, the system should inform the user of the failure and offer to retry.
**Validates: Requirements 7.6**

### Error Handling Properties

Property 34: Low confidence handling
*For any* speech recognition result with confidence below threshold, the system should ask the user to repeat their input more clearly.
**Validates: Requirements 9.1**

Property 35: Intent detection fallback
*For any* conversation where intent cannot be determined after 2 attempts, the system should provide example questions to guide the user.
**Validates: Requirements 9.2**

Property 36: Technical error recovery
*For any* technical error (API failure, timeout, exception), the system should respond with a Tamil apology and suggest the user call back.
**Validates: Requirements 9.3**

Property 37: Noise interference handling
*For any* audio with high background noise levels, the system should request the user move to a quieter location.
**Validates: Requirements 9.4**

Property 38: Unsupported scheme handling
*For any* query about a scheme not in the configuration, the system should acknowledge the limitation and suggest schemes that are supported.
**Validates: Requirements 9.5**

Property 39: Error logging
*For any* error that occurs during a call, an error log entry should be created with the call session_id and error details.
**Validates: Requirements 9.6**

### Architecture Properties

Property 40: RAG independence from eligibility
*For any* eligibility evaluation, changing the RAG system output should not change the eligibility result (eligible/not eligible).
**Validates: Requirements 10.2**

Property 41: Event routing
*For any* telephony event (call_start, call_end, dtmf_input), the correct Lambda function should be invoked via API Gateway.
**Validates: Requirements 10.3**

Property 42: Service failure resilience
*For any* external service failure (Transcribe, Polly, Bedrock unavailable), the system should handle the failure gracefully without crashing.
**Validates: Requirements 10.6**

### Performance Properties

Property 43: Processing latency
*For any* user utterance, the system should begin processing (invoke intent detection) within 1 second of speech completion.
**Validates: Requirements 11.1**

Property 44: Response generation latency
*For any* completed analysis, the system should begin speaking the response within 3 seconds.
**Validates: Requirements 11.2**

Property 45: RAG retrieval latency
*For any* scheme information query, the RAG system should retrieve relevant documents within 2 seconds.
**Validates: Requirements 11.4**

Property 46: Eligibility evaluation latency
*For any* set of user slots and scheme, the eligibility engine should complete evaluation within 500 milliseconds.
**Validates: Requirements 11.5**

### Security and Privacy Properties

Property 47: Audio retention limits
*For any* audio recording created for transcription, the audio should be deleted immediately after transcription completes.
**Validates: Requirements 12.1**

Property 48: Data encryption at rest
*For any* personal information stored in Call_State_Store (name, age, phone, location), the data should be encrypted at rest.
**Validates: Requirements 12.2**

Property 49: Transport encryption
*For any* data transmission between system components, the connection should use TLS encryption.
**Validates: Requirements 12.3**

Property 50: Data deletion compliance
*For any* user deletion request, all call history and personal information should be deleted within 7 days.
**Validates: Requirements 12.5**

## Error Handling

### Error Categories

**1. Speech Recognition Errors**
- Low confidence transcription (< 0.7)
- Audio quality issues (noise, distortion)
- Unsupported language/dialect
- Silence timeout

**Handling:**
- Ask user to repeat more clearly
- Suggest moving to quieter location
- Provide example phrases
- After 3 failures, offer to connect to human operator (future)

**2. Intent Detection Errors**
- Ambiguous intent (multiple intents with similar confidence)
- No matching intent
- Out-of-scope query

**Handling:**
- Ask clarifying questions for ambiguous intents
- Provide example questions for no match
- Acknowledge limitation and suggest supported topics for out-of-scope

**3. Slot Extraction Errors**
- Invalid slot value (e.g., age = -5)
- Missing required slots after multiple attempts
- Conflicting information

**Handling:**
- Validate extracted values and ask for correction if invalid
- After 3 attempts, use default or skip optional slots
- Ask user to clarify conflicting information

**4. Eligibility Engine Errors**
- Missing scheme configuration
- Invalid rule syntax
- Incomplete slot data

**Handling:**
- Log error and notify administrators
- Inform user the scheme is temporarily unavailable
- Suggest alternative schemes

**5. RAG System Errors**
- No relevant documents found
- Embedding service failure
- LLM generation failure

**Handling:**
- Provide basic scheme information from configuration
- Retry with exponential backoff
- Fall back to template responses

**6. External Service Errors**
- Transcribe unavailable
- Polly unavailable
- Bedrock/OpenAI unavailable
- DynamoDB unavailable
- SNS unavailable

**Handling:**
- Retry with exponential backoff (max 3 attempts)
- Use circuit breaker pattern to prevent cascading failures
- Provide graceful degradation (e.g., skip SMS if SNS fails)
- Inform user and suggest calling back

**7. Telephony Errors**
- Call dropped
- Poor connection quality
- DTMF input errors

**Handling:**
- Preserve session state for 10 minutes
- Allow call resumption with session ID
- Detect poor quality and inform user

### Error Response Templates

All error responses should be in Tamil and maintain a helpful, apologetic tone:

```python
ERROR_RESPONSES = {
    "speech_not_understood": "மன்னிக்கவும், உங்கள் பேச்சை என்னால் புரிந்து கொள்ள முடியவில்லை. தயவுசெய்து மீண்டும் தெளிவாக சொல்லுங்கள்.",
    "intent_unclear": "மன்னிக்கவும், நீங்கள் என்ன தகவல் வேண்டும் என்று எனக்கு புரியவில்லை. உதாரணமாக, 'நான் முதியோர் ஓய்வூதியத்திற்கு தகுதியானவரா?' என்று கேட்கலாம்.",
    "technical_error": "மன்னிக்கவும், தொழில்நுட்ப பிரச்சனை ஏற்பட்டுள்ளது. தயவுசெய்து சிறிது நேரம் கழித்து மீண்டும் அழைக்கவும்.",
    "scheme_unavailable": "மன்னிக்கவும், அந்த திட்டத்தின் தகவல் தற்போது கிடைக்கவில்லை. வேறு திட்டங்களைப் பற்றி கேட்கலாம்.",
    "noisy_environment": "மன்னிக்கவும், பின்னணி சத்தம் அதிகமாக உள்ளது. தயவுசெய்து அமைதியான இடத்திற்கு சென்று பேசுங்கள்."
}
```

### Logging and Monitoring

All errors should be logged with:
- Timestamp
- Session ID
- Error type and message
- Component that raised the error
- User context (anonymized)
- Stack trace (for technical errors)

Critical errors should trigger alerts for immediate investigation.

## Testing Strategy

### Dual Testing Approach

This system requires both unit testing and property-based testing for comprehensive coverage:

**Unit Tests** focus on:
- Specific examples of scheme eligibility (e.g., 60-year-old with ₹20,000 income for old age pension)
- Edge cases (boundary ages, income limits, missing optional fields)
- Error conditions (invalid inputs, service failures, malformed data)
- Integration points (API Gateway → Lambda, Lambda → AWS services)
- Tamil language formatting and transliteration

**Property-Based Tests** focus on:
- Universal properties that hold across all inputs (determinism, completeness, timing)
- Conversation flow invariants (state consistency, no information loss)
- Security properties (encryption, data retention, access control)
- Performance properties (latency bounds across random inputs)

### Property-Based Testing Configuration

**Framework:** Use `hypothesis` for Python or `fast-check` for TypeScript/JavaScript

**Configuration:**
- Minimum 100 iterations per property test
- Each test tagged with: `Feature: voice-first-ai-rural-india, Property {N}: {property_text}`
- Use custom generators for domain-specific types (Tamil text, phone numbers, slot values)

**Example Property Test Structure:**

```python
from hypothesis import given, strategies as st
import pytest

# Custom generators
tamil_text = st.text(alphabet=st.characters(whitelist_categories=('Lo',), 
                                           whitelist_characters='அ-ஔ'))
age = st.integers(min_value=0, max_value=120)
phone_number = st.from_regex(r'^[6-9]\d{9}$')

@given(slots=st.fixed_dictionaries({
    'age': age,
    'income': st.integers(min_value=0, max_value=1000000),
    'education': st.sampled_from(['no_formal', 'primary', 'secondary', 
                                   'higher_secondary', 'graduate', 'postgraduate'])
}))
@pytest.mark.property_test
@pytest.mark.tag("Feature: voice-first-ai-rural-india, Property 11: Deterministic eligibility")
def test_eligibility_determinism(slots):
    """For any set of user slots and scheme ID, evaluating eligibility 
    multiple times should always produce the same result."""
    engine = EligibilityEngine()
    scheme_id = "tn_old_age_pension"
    
    result1 = engine.evaluate_eligibility(slots, scheme_id)
    result2 = engine.evaluate_eligibility(slots, scheme_id)
    
    assert result1.eligible == result2.eligible
    assert result1.criteria_met == result2.criteria_met
    assert result1.reasoning == result2.reasoning
```

### Unit Test Examples

**Scheme Eligibility Tests:**
```python
def test_old_age_pension_eligible():
    """Test specific example of eligible user for old age pension"""
    engine = EligibilityEngine()
    slots = {'age': 65, 'income': 20000}
    result = engine.evaluate_eligibility(slots, 'tn_old_age_pension')
    
    assert result.eligible == True
    assert result.criteria_met['age'] == True
    assert result.criteria_met['income'] == True

def test_old_age_pension_boundary_age():
    """Test boundary condition: exactly 60 years old"""
    engine = EligibilityEngine()
    slots = {'age': 60, 'income': 20000}
    result = engine.evaluate_eligibility(slots, 'tn_old_age_pension')
    
    assert result.eligible == True

def test_old_age_pension_income_exceeds():
    """Test ineligibility due to income exceeding limit"""
    engine = EligibilityEngine()
    slots = {'age': 65, 'income': 30000}
    result = engine.evaluate_eligibility(slots, 'tn_old_age_pension')
    
    assert result.eligible == False
    assert result.criteria_met['age'] == True
    assert result.criteria_met['income'] == False
    assert 'income' in result.reasoning.lower()
```

**Conversation Flow Tests:**
```python
def test_greeting_on_call_start():
    """Test that greeting is sent when call starts"""
    manager = ConversationManager()
    session = manager.start_call('+919876543210')
    
    assert session.state == ConversationState.GREETING
    assert session.phone_number == '+919876543210'
    
def test_slot_extraction_from_utterance():
    """Test extracting age and education from Tamil utterance"""
    extractor = SlotExtractor()
    utterance = "எனக்கு 25 வயசு, நான் பட்டதாரி"
    result = extractor.extract_slots(utterance, ['age', 'education'], {})
    
    assert result.slots['age'] == 25
    assert result.slots['education'] == 'graduate'
```

**Error Handling Tests:**
```python
def test_low_confidence_triggers_retry():
    """Test that low confidence transcription triggers retry prompt"""
    manager = ConversationManager()
    session = manager.start_call('+919876543210')
    
    # Simulate low confidence transcription
    with patch('speech_recognizer.confidence', return_value=0.5):
        response = manager.process_utterance(session.session_id, "unclear audio")
        
    assert "மீண்டும்" in response  # "again" in Tamil
    assert "தெளிவாக" in response  # "clearly" in Tamil

def test_service_failure_graceful_handling():
    """Test graceful handling when Transcribe service fails"""
    manager = ConversationManager()
    session = manager.start_call('+919876543210')
    
    with patch('boto3.client') as mock_client:
        mock_client.side_effect = Exception("Service unavailable")
        response = manager.process_utterance(session.session_id, "test")
        
    assert "மன்னிக்கவும்" in response  # "sorry" in Tamil
    assert "தொழில்நுட்ப பிரச்சனை" in response  # "technical problem" in Tamil
```

### Integration Testing

**End-to-End Call Flow:**
- Simulate complete call from dial to hangup
- Verify all components are invoked in correct order
- Validate session state transitions
- Confirm SMS delivery

**AWS Service Integration:**
- Test Lambda invocation from API Gateway
- Test DynamoDB read/write operations
- Test S3 document retrieval
- Test SNS SMS sending
- Test Transcribe/Polly integration

**Telephony Integration:**
- Test webhook handling from Exotel/Twilio
- Test audio streaming
- Test call control (hold, transfer, hangup)

### Test Data

**Scheme Configurations:**
- Create test configurations for 3-5 schemes
- Include simple (1-2 criteria) and complex (5+ criteria) schemes
- Cover different logic types (AND, OR, nested)

**Tamil Speech Corpus:**
- Collect 100+ Tamil utterances covering all intents
- Include regional accent variations
- Include noisy and clear audio samples
- Cover different age groups and speaking styles

**Document Repository:**
- Store sample scheme documents in test S3 bucket
- Include documents in Tamil and English
- Test with different document formats (PDF, text)

### Performance Testing

**Load Testing:**
- Simulate 10-50 concurrent calls
- Measure response times under load
- Identify bottlenecks

**Latency Testing:**
- Measure end-to-end latency for each component
- Verify latency requirements are met (Properties 43-46)
- Test with different network conditions

### Security Testing

**Data Protection:**
- Verify encryption at rest and in transit
- Test data deletion functionality
- Verify no PII in logs

**Access Control:**
- Test IAM role permissions
- Verify least privilege principle
- Test unauthorized access attempts

### MVP Testing Priorities

For the hackathon MVP, prioritize:
1. Core eligibility logic for 2-3 schemes (unit tests)
2. Conversation flow (integration tests)
3. Tamil speech recognition accuracy (manual testing with sample audio)
4. End-to-end call simulation (integration test)
5. Key properties: determinism (Property 11), completeness (Property 12), session management (Properties 22-24)

Defer for post-MVP:
- Comprehensive property-based testing (all 50 properties)
- Load and performance testing
- Security penetration testing
- Extensive Tamil corpus testing
