# Requirements Document: Teach-the-Tutor - Active Recall Coach

**Project Name:** Teach-the-Tutor: Active Recall Coach  
**Team Name:** Gravity Falls  
**Team Leader:** Suyash Sahu  
**Track:** AI for Learning & Developer Productivity (Student Track)  
**Date:** January 24, 2026

---

## 1. Executive Summary

The Teach-the-Tutor: Active Recall Coach is an AI-powered voice agent system that revolutionizes learning through role reversal. Built on the principle that "the best way to learn is to teach," this system enables students to actively demonstrate their understanding by teaching concepts back to an AI agent, which evaluates their explanations and tracks concept-level mastery.

---

## 2. Problem Statement

### 2.1 Current Challenges
- **Passive Learning Dominance:** Most e-learning platforms rely on passive content consumption (reading, watching videos) without active engagement mechanisms
- **Poor Retention Rates:** Studies show that passive learning results in only 10-30% retention compared to 75-90% for active teaching methods
- **Limited Feedback Quality:** Traditional platforms provide binary right/wrong feedback without nuanced understanding assessment
- **Engagement Deficit:** Text-based learning lacks the natural engagement of conversational interaction
- **Mastery Tracking Gap:** Existing systems don't effectively track conceptual understanding across multiple dimensions

### 2.2 Target Audience
- Students aged 15-25 learning programming concepts
- Self-learners seeking effective retention techniques
- Educational institutions looking for active learning tools
- Corporate training programs for developer onboarding

---

## 3. Functional Requirements

### 3.1 Core Features

#### FR1: Multi-Mode Learning System
- **FR1.1:** System shall support three distinct learning modes:
  - **Learn Mode:** AI explains concepts with clear summaries
  - **Quiz Mode:** AI asks questions and evaluates user responses
  - **Teach-Back Mode:** User explains concepts to AI and receives feedback

#### FR2: Voice Agent Personalities
- **FR2.1:** System shall use Murf Falcon TTS with three distinct voices:
  - Matthew (Learn Mode) - Clear, instructional tone
  - Alicia (Quiz Mode) - Engaging, questioning tone
  - Ken (Teach-Back Mode) - Patient, evaluative tone

#### FR3: Content Management
- **FR3.1:** System shall load learning content from structured JSON file
- **FR3.2:** Each concept shall include:
  - Unique identifier (id)
  - Concept title
  - Detailed summary/explanation
  - Sample questions for quiz/teach-back
- **FR3.3:** Initial content shall cover programming fundamentals:
  - Variables
  - Loops (for/while)
  - Conditionals
  - Functions
  - Data structures basics

#### FR4: Agent Handoff & Context Management
- **FR4.1:** System shall enable seamless transitions between modes
- **FR4.2:** User shall be able to switch modes via voice command
- **FR4.3:** Context shall be preserved across mode switches
- **FR4.4:** Main coordinator agent shall greet users and route to appropriate mode

#### FR5: Real-Time Voice Interaction
- **FR5.1:** System shall support natural voice conversations
- **FR5.2:** Response latency shall be under 2 seconds
- **FR5.3:** System shall handle conversational interruptions gracefully

### 3.2 Advanced Features (Optional)

#### FR6: Concept Mastery Tracking
- **FR6.1:** System shall track per-concept metrics:
  - Times explained (learn mode usage)
  - Times quizzed (quiz mode attempts)
  - Times taught back (teach-back mode attempts)
  - Last score (0-100 scale)
  - Running average score
- **FR6.2:** Data shall persist across sessions

#### FR7: Teach-Back Evaluation Tool
- **FR7.1:** System shall automatically score user explanations (0-100)
- **FR7.2:** Evaluation shall compare user explanation against concept summary
- **FR7.3:** System shall provide 1-2 sentence targeted feedback
- **FR7.4:** Scoring criteria:
  - Completeness (40%): Coverage of key points
  - Accuracy (35%): Correctness of information
  - Clarity (25%): Coherence of explanation

#### FR8: Personalized Learning Insights
- **FR8.1:** User shall be able to query "Which concepts am I weakest at?"
- **FR8.2:** System shall recommend practice plans based on performance
- **FR8.3:** System shall visualize progress trends

#### FR9: Database Integration
- **FR9.1:** System shall use SQLite/MongoDB for persistent storage
- **FR9.2:** Database shall store:
  - User session data
  - Concept mastery metrics
  - Historical performance records
  - Timestamps for all interactions

---

## 4. Non-Functional Requirements

### 4.1 Performance
- **NFR1:** Voice response latency < 2 seconds
- **NFR2:** System shall handle concurrent sessions (5+ users)
- **NFR3:** Content loading time < 500ms
- **NFR4:** Database queries < 100ms

### 4.2 Scalability
- **NFR5:** System architecture shall support addition of new concepts without code changes
- **NFR6:** System shall support multiple subjects beyond programming
- **NFR7:** Agent handoff mechanism shall scale to 5+ specialized agents

### 4.3 Reliability
- **NFR8:** System uptime shall be 99%+
- **NFR9:** Graceful error handling for voice recognition failures
- **NFR10:** Auto-recovery from agent disconnections

### 4.4 Usability
- **NFR11:** First-time users shall complete full learning cycle within 5 minutes
- **NFR12:** Voice commands shall be intuitive and natural
- **NFR13:** System shall provide clear audio feedback for all actions

### 4.5 Security
- **NFR14:** User session data shall be isolated
- **NFR15:** No personally identifiable information (PII) shall be stored without consent
- **NFR16:** API keys shall be stored securely in environment variables

### 4.6 Compatibility
- **NFR17:** System shall work on modern browsers (Chrome, Firefox, Safari)
- **NFR18:** Minimum browser requirements: WebRTC support, Web Audio API
- **NFR19:** Mobile browser support (Android/iOS)

---

## 5. Technical Requirements

### 5.1 Technology Stack
- **Backend:** Python 3.10+, LiveKit Agents Framework
- **Voice Services:** Murf Falcon TTS API, LiveKit STT
- **AI/ML:** OpenAI GPT-4 / Anthropic Claude for evaluation
- **Database:** SQLite (development), MongoDB (production)
- **Real-time Communication:** LiveKit WebRTC infrastructure
- **Content Storage:** JSON for concepts, Database for user data

### 5.2 APIs & SDKs
- LiveKit Python SDK
- Murf Falcon TTS API
- OpenAI/Anthropic API for LLM
- Python libraries: asyncio, aiohttp, pydantic

### 5.3 Development Environment
- Python virtual environment
- Git version control
- Docker for containerization
- Environment variables for configuration

---

## 6. User Stories

### 6.1 Learn Mode
**US1:** As a student, I want the AI to explain programming concepts clearly so that I can understand the fundamentals.

**Acceptance Criteria:**
- Agent greets me and explains the concept in simple language
- Explanation covers key points from concept summary
- I can ask for clarification or examples
- I can switch to quiz or teach-back mode

### 6.2 Quiz Mode
**US2:** As a learner, I want to test my knowledge through interactive questions so that I can identify knowledge gaps.

**Acceptance Criteria:**
- Agent asks relevant questions about the concept
- I can answer via voice
- Agent provides feedback on correctness
- Multiple questions available per concept

### 6.3 Teach-Back Mode
**US3:** As a student, I want to explain concepts back to the AI so that I can solidify my understanding through teaching.

**Acceptance Criteria:**
- Agent prompts me to explain the concept
- I can provide explanation in my own words
- Agent evaluates my explanation with a score
- Agent provides specific feedback on what was good and what was missing

### 6.4 Mastery Tracking (Advanced)
**US4:** As a learner, I want to see which concepts I'm weak in so that I can focus my practice effectively.

**Acceptance Criteria:**
- I can ask "What are my weakest concepts?"
- System shows concepts ranked by performance
- Recommendations provided for practice plan
- Historical data accessible

---

## 7. Data Models

### 7.1 Concept Structure (JSON)
```json
{
  "id": "string (unique identifier)",
  "title": "string (concept name)",
  "category": "string (e.g., basics, intermediate)",
  "summary": "string (detailed explanation)",
  "key_points": ["array of critical points"],
  "sample_question": "string (quiz question)",
  "teach_back_prompt": "string (prompt for teach-back)"
}
```

### 7.2 Mastery Data (Database)
```json
{
  "user_id": "string",
  "concept_id": "string",
  "times_explained": "integer",
  "times_quizzed": "integer",
  "times_taught_back": "integer",
  "scores": ["array of teach-back scores"],
  "last_score": "float (0-100)",
  "avg_score": "float (0-100)",
  "last_accessed": "timestamp",
  "created_at": "timestamp"
}
```

### 7.3 Session State
```python
{
  "session_id": "string",
  "user_id": "string",
  "current_mode": "string (learn/quiz/teach_back)",
  "current_concept": "string (concept_id)",
  "context": "dict (conversation history)",
  "started_at": "timestamp"
}
```

---

## 8. Success Metrics

### 8.1 Engagement Metrics
- Average session duration > 10 minutes
- Mode switch rate (indicates exploration)
- Return user rate > 60%

### 8.2 Learning Effectiveness
- Average teach-back score improvement over time
- Concept completion rate > 80%
- User-reported confidence increase

### 8.3 Technical Metrics
- System uptime > 99%
- Average response latency < 2s
- Error rate < 1%

---

## 9. Constraints & Assumptions

### 9.1 Constraints
- API rate limits (Murf Falcon, OpenAI)
- LiveKit concurrent connection limits
- Browser WebRTC compatibility requirements
- Budget constraints for cloud hosting

### 9.2 Assumptions
- Users have stable internet connection (>1 Mbps)
- Users have working microphone and speakers
- Users are comfortable with voice interaction
- Content is primarily in English

---

## 10. Future Enhancements

### 10.1 Phase 2 Features
- Multi-language support (Hindi, regional languages)
- Visual diagram generation for concepts
- Collaborative learning (multiple students)
- Gamification (points, badges, leaderboards)

### 10.2 Phase 3 Features
- Custom content creation by teachers
- Integration with LMS platforms
- Mobile app (iOS/Android)
- Offline mode with cached content

---

## 11. Acceptance Criteria

The project shall be considered complete when:
1. All three modes (learn, quiz, teach-back) are functional
2. Users can seamlessly switch between modes
3. Voice agents use distinct Murf Falcon personalities
4. Content loads from JSON file correctly
5. Context preservation works across handoffs
6. Basic user testing shows positive engagement
7. System meets performance requirements (response time, uptime)
8. Documentation is complete and deployment successful

---

**Document Version:** 1.0  
**Last Updated:** January 24, 2026  
**Prepared by:** Suyash Sahu, Gravity Falls Team


# Design Document: Teach-the-Tutor - Active Recall Coach

**Project Name:** Teach-the-Tutor: Active Recall Coach  
**Team Name:** Gravity Falls  
**Team Leader:** Suyash Sahu  
**Track:** AI for Learning & Developer Productivity (Student Track)  
**Date:** January 24, 2026

---

## 1. Architecture Overview

### 1.1 System Architecture
The system follows a **multi-agent voice architecture** with specialized agents for each learning mode, orchestrated through LiveKit's agent framework with real-time WebRTC communication.

```
┌─────────────────────────────────────────────────────────────┐
│                        User Interface                        │
│                   (Web Browser + WebRTC)                     │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                   LiveKit Server Layer                       │
│              (Real-time Audio Streaming)                     │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                  Agent Orchestration Layer                   │
│  ┌──────────────────────────────────────────────────────┐   │
│  │         Main Coordinator Agent                       │   │
│  │    (Greeting, Routing, Context Management)           │   │
│  └──────┬───────────────┬───────────────┬───────────────┘   │
│         │               │               │                    │
│    ┌────▼────┐     ┌───▼────┐     ┌───▼─────┐              │
│    │ Learn   │     │ Quiz   │     │ Teach   │              │
│    │ Agent   │     │ Agent  │     │ Back    │              │
│    │(Matthew)│     │(Alicia)│     │ Agent   │              │
│    │         │     │        │     │ (Ken)   │              │
│    └─────────┘     └────────┘     └─────────┘              │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                    Services Layer                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ Murf Falcon  │  │   OpenAI     │  │  LiveKit     │      │
│  │  TTS API     │  │   LLM API    │  │   STT        │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                     Data Layer                               │
│  ┌──────────────────┐         ┌──────────────────┐          │
│  │ Content JSON     │         │  Database        │          │
│  │ (Concepts)       │         │  (User Mastery)  │          │
│  └──────────────────┘         └──────────────────┘          │
└─────────────────────────────────────────────────────────────┘
```

### 1.2 Design Principles
1. **Modularity:** Each agent is independent and specialized
2. **Context Preservation:** State maintained across agent transitions
3. **Real-time First:** Voice interaction prioritized over text
4. **Scalability:** Easy addition of new modes and concepts
5. **Fail-Safe:** Graceful degradation on service failures

---

## 2. Component Design

### 2.1 Main Coordinator Agent

**Purpose:** Entry point for user, handles greeting, mode selection, and routing.

**Responsibilities:**
- Welcome users and explain available modes
- Parse user intent for mode selection
- Initiate handoffs to specialized agents
- Maintain session state
- Handle mode switch requests

**Key Functions:**
```python
class CoordinatorAgent:
    async def greet_user(self) -> str:
        """Initial greeting explaining system capabilities"""

    async def route_to_mode(self, mode: str, context: dict) -> AgentHandoff:
        """Route user to appropriate learning mode agent"""

    async def handle_mode_switch(self, new_mode: str) -> None:
        """Handle transitions between modes"""
```

**Voice Personality:**
- Neutral, welcoming tone
- Clear instructions
- Efficient routing

---

### 2.2 Learn Mode Agent (Matthew Voice)

**Purpose:** Explain concepts clearly using educational narrative.

**Responsibilities:**
- Load concept content from JSON
- Deliver structured explanations
- Answer clarification questions
- Provide examples when requested
- Detect when user wants to test knowledge

**Key Functions:**
```python
class LearnAgent:
    def __init__(self, voice="Matthew"):
        self.voice = voice
        self.tts_service = MurfFalconTTS()

    async def explain_concept(self, concept_id: str) -> str:
        """Generate and deliver concept explanation"""
        concept = load_concept(concept_id)
        explanation = format_explanation(concept)
        await self.speak(explanation)

    async def provide_example(self, concept_id: str) -> str:
        """Give practical code examples"""

    async def answer_question(self, question: str, context: dict) -> str:
        """Handle clarification questions"""
```

**Interaction Flow:**
1. User enters Learn Mode
2. Agent asks which concept to learn
3. Agent delivers structured explanation
4. Agent offers examples or clarifications
5. Agent suggests quiz or teach-back when ready

---

### 2.3 Quiz Mode Agent (Alicia Voice)

**Purpose:** Test knowledge through interactive Q&A.

**Responsibilities:**
- Ask questions from concept database
- Evaluate user responses
- Provide immediate feedback
- Track correct/incorrect answers
- Adapt difficulty based on performance

**Key Functions:**
```python
class QuizAgent:
    def __init__(self, voice="Alicia"):
        self.voice = voice
        self.evaluator = LLMEvaluator()

    async def ask_question(self, concept_id: str) -> str:
        """Pose question to user"""

    async def evaluate_answer(self, question: str, user_answer: str, 
                             correct_answer: str) -> dict:
        """Evaluate user response"""
        result = {
            "is_correct": bool,
            "feedback": str,
            "score": int
        }
        return result

    async def provide_hints(self, question: str) -> str:
        """Give hints if user is stuck"""
```

**Interaction Flow:**
1. User enters Quiz Mode
2. Agent asks about concept selection
3. Agent poses question
4. User responds verbally
5. Agent evaluates and provides feedback
6. Process repeats for multiple questions
7. Summary provided at end

---

### 2.4 Teach-Back Mode Agent (Ken Voice)

**Purpose:** Let user explain concepts and evaluate understanding.

**Responsibilities:**
- Prompt user to teach concept
- Listen to user explanation
- Score explanation quality (0-100)
- Identify missing key points
- Provide constructive feedback
- Update mastery metrics

**Key Functions:**
```python
class TeachBackAgent:
    def __init__(self, voice="Ken"):
        self.voice = voice
        self.evaluator = TeachBackEvaluator()

    async def prompt_teaching(self, concept_id: str) -> str:
        """Ask user to explain concept"""

    async def evaluate_explanation(self, concept_id: str, 
                                   user_explanation: str) -> dict:
        """Score and analyze user's teaching"""
        concept_summary = load_concept(concept_id)['summary']

        result = self.evaluator.score(
            reference=concept_summary,
            explanation=user_explanation
        )

        return {
            "score": float,  # 0-100
            "completeness": float,  # 0-100
            "accuracy": float,  # 0-100
            "clarity": float,  # 0-100
            "feedback": str,  # 1-2 sentences
            "missing_points": list  # key points not mentioned
        }

    async def update_mastery(self, user_id: str, concept_id: str, 
                            score: float) -> None:
        """Update database with performance metrics"""
```

**Interaction Flow:**
1. User enters Teach-Back Mode
2. Agent asks which concept to explain
3. Agent prompts: "Explain [concept] to me as if I'm a beginner"
4. User provides explanation
5. Agent evaluates against reference
6. Agent provides score and detailed feedback
7. Agent highlights missing key points
8. Mastery database updated

---

## 3. Data Design

### 3.1 Content Structure (JSON)

**File:** `tutor_content.json`

```json
[
  {
    "id": "variables",
    "title": "Variables in Programming",
    "category": "basics",
    "summary": "A variable is a named container that stores a value in computer memory. Think of it as a labeled box where you can put data and retrieve it later. Variables allow programs to work with dynamic data that can change during execution. In most languages, you declare a variable with a name and optionally specify its type.",
    "key_points": [
      "Variables store data values",
      "Each variable has a name (identifier)",
      "Variables can be reassigned new values",
      "Different types (int, float, string, etc.)",
      "Must be declared before use in some languages"
    ],
    "examples": [
      "int age = 25; // Stores an integer",
      "string name = 'John'; // Stores text",
      "float price = 19.99; // Stores decimal"
    ],
    "sample_question": "What is a variable and why do we need them in programming?",
    "quiz_questions": [
      {
        "question": "What is the purpose of a variable?",
        "answer": "To store and retrieve data values that can change during program execution"
      },
      {
        "question": "Can you change the value of a variable after it's created?",
        "answer": "Yes, in most cases variables can be reassigned new values (except constants)"
      }
    ],
    "teach_back_prompt": "Explain to me what variables are and why they're important in programming. Give me an example."
  },
  {
    "id": "loops",
    "title": "Loops (Iteration)",
    "category": "basics",
    "summary": "Loops are control structures that repeat a block of code multiple times. They're essential for automating repetitive tasks. The two main types are 'for loops' (when you know how many times to repeat) and 'while loops' (when you repeat until a condition is false). Loops save time and reduce code duplication.",
    "key_points": [
      "Loops repeat code automatically",
      "For loops: fixed number of iterations",
      "While loops: condition-based repetition",
      "Each repetition is called an iteration",
      "Loop variables track current iteration"
    ],
    "examples": [
      "for (int i = 0; i < 5; i++) { print(i); }",
      "while (count < 10) { count++; }"
    ],
    "sample_question": "What's the difference between a for loop and a while loop?",
    "quiz_questions": [
      {
        "question": "When should you use a for loop versus a while loop?",
        "answer": "Use for loops when you know the number of iterations in advance; use while loops when repeating based on a condition"
      },
      {
        "question": "What happens if a while loop's condition never becomes false?",
        "answer": "It creates an infinite loop that runs forever, potentially crashing the program"
      }
    ],
    "teach_back_prompt": "Teach me about loops in programming. Explain the different types and when to use each."
  },
  {
    "id": "conditionals",
    "title": "Conditional Statements",
    "category": "basics",
    "summary": "Conditionals allow programs to make decisions based on conditions. The most common are if, else if, and else statements. They evaluate boolean expressions (true/false) and execute different code blocks based on the result. Conditionals enable dynamic program behavior.",
    "key_points": [
      "Conditionals enable decision-making in code",
      "if: executes when condition is true",
      "else: executes when condition is false",
      "else if: checks multiple conditions",
      "Conditions evaluate to true or false"
    ],
    "examples": [
      "if (age >= 18) { print('Adult'); }",
      "if (score >= 90) { grade = 'A'; } else { grade = 'B'; }"
    ],
    "sample_question": "How do conditional statements help programs make decisions?",
    "quiz_questions": [
      {
        "question": "What's the difference between if and else?",
        "answer": "if executes when condition is true; else executes when condition is false"
      }
    ],
    "teach_back_prompt": "Explain conditional statements to me. How do they work and why are they useful?"
  },
  {
    "id": "functions",
    "title": "Functions",
    "category": "intermediate",
    "summary": "Functions are reusable blocks of code that perform specific tasks. They take inputs (parameters), process them, and often return outputs. Functions promote code organization, reusability, and maintainability. They're defined once and can be called multiple times.",
    "key_points": [
      "Functions are reusable code blocks",
      "Take inputs via parameters",
      "Return outputs via return statement",
      "Promote code organization",
      "Reduce code duplication"
    ],
    "examples": [
      "function add(a, b) { return a + b; }",
      "int multiply(int x, int y) { return x * y; }"
    ],
    "sample_question": "What are functions and why are they important?",
    "quiz_questions": [
      {
        "question": "What's the difference between parameters and arguments?",
        "answer": "Parameters are placeholders in function definition; arguments are actual values passed when calling"
      }
    ],
    "teach_back_prompt": "Teach me about functions in programming. What are they and why do we use them?"
  }
]
```

### 3.2 Database Schema (SQLite/MongoDB)

**Table: user_mastery**
```sql
CREATE TABLE user_mastery (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    user_id TEXT NOT NULL,
    concept_id TEXT NOT NULL,
    times_explained INTEGER DEFAULT 0,
    times_quizzed INTEGER DEFAULT 0,
    times_taught_back INTEGER DEFAULT 0,
    last_score REAL DEFAULT 0.0,
    avg_score REAL DEFAULT 0.0,
    scores_history TEXT,  -- JSON array of scores
    last_accessed TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(user_id, concept_id)
);
```

**Table: sessions**
```sql
CREATE TABLE sessions (
    session_id TEXT PRIMARY KEY,
    user_id TEXT NOT NULL,
    started_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    ended_at TIMESTAMP,
    total_duration INTEGER,  -- seconds
    modes_used TEXT,  -- JSON array
    concepts_covered TEXT  -- JSON array
);
```

---

## 4. Agent Handoff Design

### 4.1 Tool-Based Handoff Pattern

Using LiveKit's tool-based handoff mechanism:

```python
from livekit.agents import llm, Agent

# Define handoff tools
class LearningModeTools:
    @llm.ai_callable()
    def switch_to_learn_mode(self, concept_id: str):
        """Switch to learn mode to get concept explanation"""
        return AgentHandoff(
            agent=learn_agent,
            context={
                "mode": "learn",
                "concept_id": concept_id,
                "previous_mode": self.current_mode
            }
        )

    @llm.ai_callable()
    def switch_to_quiz_mode(self, concept_id: str):
        """Switch to quiz mode to test knowledge"""
        return AgentHandoff(
            agent=quiz_agent,
            context={
                "mode": "quiz",
                "concept_id": concept_id,
                "previous_mode": self.current_mode
            }
        )

    @llm.ai_callable()
    def switch_to_teach_back_mode(self, concept_id: str):
        """Switch to teach-back mode to explain concept"""
        return AgentHandoff(
            agent=teach_back_agent,
            context={
                "mode": "teach_back",
                "concept_id": concept_id,
                "previous_mode": self.current_mode
            }
        )
```

### 4.2 Context Preservation

```python
# Shared state across agents
class SharedContext:
    def __init__(self):
        self.user_id = None
        self.current_concept = None
        self.mode_history = []
        self.conversation_history = []

    def update_context(self, new_data: dict):
        """Update shared context on handoff"""
        self.mode_history.append({
            "mode": new_data.get("mode"),
            "timestamp": datetime.now(),
            "concept_id": new_data.get("concept_id")
        })
```

---

## 5. Teach-Back Evaluator Design

### 5.1 Evaluation Algorithm

```python
class TeachBackEvaluator:
    def __init__(self, llm_client):
        self.llm = llm_client

    async def score(self, reference: str, explanation: str) -> dict:
        """
        Evaluate user explanation using LLM
        """
        prompt = f"""
        You are an expert educator evaluating a student's explanation.

        Reference Concept Summary:
        {reference}

        Student's Explanation:
        {explanation}

        Evaluate the explanation on three criteria (0-100 each):
        1. Completeness: Does it cover the key points?
        2. Accuracy: Is the information correct?
        3. Clarity: Is it easy to understand?

        Provide:
        - Scores for each criterion
        - Overall score (weighted average: completeness 40%, accuracy 35%, clarity 25%)
        - Brief feedback (1-2 sentences)
        - List of missing key points

        Respond in JSON format.
        """

        response = await self.llm.complete(prompt)
        result = json.loads(response)

        # Calculate weighted overall score
        overall = (
            result['completeness'] * 0.40 +
            result['accuracy'] * 0.35 +
            result['clarity'] * 0.25
        )

        return {
            "score": overall,
            "completeness": result['completeness'],
            "accuracy": result['accuracy'],
            "clarity": result['clarity'],
            "feedback": result['feedback'],
            "missing_points": result['missing_points']
        }
```

### 5.2 Feedback Generation

```python
def generate_feedback(evaluation: dict) -> str:
    """Convert evaluation to natural language feedback"""
    score = evaluation['score']

    if score >= 85:
        prefix = "Excellent explanation!"
    elif score >= 70:
        prefix = "Good job!"
    elif score >= 50:
        prefix = "Not bad, but needs improvement."
    else:
        prefix = "Let's work on this."

    feedback = f"{prefix} {evaluation['feedback']}"

    if evaluation['missing_points']:
        feedback += f" You missed: {', '.join(evaluation['missing_points'][:2])}."

    return feedback
```

---

## 6. Voice Integration Design

### 6.1 Murf Falcon TTS Integration

```python
import aiohttp

class MurfFalconTTS:
    def __init__(self, api_key: str):
        self.api_key = api_key
        self.base_url = "https://api.murf.ai/v1/tts"

    async def synthesize(self, text: str, voice: str) -> bytes:
        """
        Convert text to speech using Murf Falcon

        Args:
            text: Text to synthesize
            voice: Voice name (Matthew, Alicia, Ken)

        Returns:
            Audio bytes (WAV format)
        """
        async with aiohttp.ClientSession() as session:
            payload = {
                "text": text,
                "voice": voice,
                "speed": 1.0,
                "pitch": 1.0,
                "format": "wav"
            }

            headers = {
                "Authorization": f"Bearer {self.api_key}",
                "Content-Type": "application/json"
            }

            async with session.post(
                self.base_url,
                json=payload,
                headers=headers
            ) as response:
                if response.status == 200:
                    return await response.read()
                else:
                    raise Exception(f"TTS failed: {response.status}")
```

### 6.2 LiveKit STT Integration

```python
from livekit import agents

class SpeechToText:
    def __init__(self, livekit_stt):
        self.stt = livekit_stt

    async def transcribe(self, audio_stream) -> str:
        """
        Transcribe user speech to text
        """
        result = await self.stt.transcribe(audio_stream)
        return result.text
```

---

## 7. User Interface Design

### 7.1 Web Interface Components

```html
<!DOCTYPE html>
<html>
<head>
    <title>Teach-the-Tutor</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            margin: 0;
            padding: 20px;
        }
        .container {
            max-width: 800px;
            margin: 0 auto;
            background: white;
            border-radius: 20px;
            padding: 30px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
        }
        h1 {
            color: #667eea;
            text-align: center;
        }
        .status-panel {
            display: flex;
            justify-content: space-between;
            padding: 15px;
            background: #f5f5f5;
            border-radius: 10px;
            margin-bottom: 20px;
        }
        .agent-avatar {
            text-align: center;
            margin: 20px 0;
        }
        .agent-avatar img {
            width: 150px;
            height: 150px;
            border-radius: 50%;
            border: 5px solid #667eea;
        }
        .controls {
            display: flex;
            gap: 10px;
            justify-content: center;
            margin: 20px 0;
        }
        button {
            padding: 12px 24px;
            border: none;
            border-radius: 8px;
            background: #667eea;
            color: white;
            cursor: pointer;
            font-size: 16px;
            transition: background 0.3s;
        }
        button:hover {
            background: #764ba2;
        }
        .mode-switcher {
            display: flex;
            gap: 10px;
            justify-content: center;
            margin: 30px 0;
        }
        .mode-btn {
            flex: 1;
            padding: 15px;
            background: #e0e7ff;
            color: #667eea;
            font-weight: bold;
        }
        .mode-btn:hover {
            background: #667eea;
            color: white;
        }
        .transcript {
            margin-top: 20px;
            padding: 20px;
            background: #f9f9f9;
            border-radius: 10px;
            max-height: 300px;
            overflow-y: auto;
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>🎯 Active Recall Coach</h1>

        <div class="status-panel">
            <span id="agent-status">● Disconnected</span>
            <span id="current-mode">Mode: Not Selected</span>
        </div>

        <div class="agent-avatar">
            <img id="agent-image" src="matthew.png" alt="Agent" />
            <h3 id="agent-name">Matthew</h3>
        </div>

        <div class="controls">
            <button id="connect-btn">🎙️ Connect</button>
            <button id="disconnect-btn">🔌 Disconnect</button>
            <button id="mute-btn">🔇 Mute</button>
        </div>

        <div class="mode-switcher">
            <button class="mode-btn" data-mode="learn">📚 Learn</button>
            <button class="mode-btn" data-mode="quiz">❓ Quiz</button>
            <button class="mode-btn" data-mode="teach_back">🎓 Teach Back</button>
        </div>

        <div class="transcript">
            <h3>Conversation</h3>
            <div id="transcript-content"></div>
        </div>
    </div>

    <script src="https://unpkg.com/livekit-client/dist/livekit-client.umd.min.js"></script>
    <script src="app.js"></script>
</body>
</html>
```

### 7.2 Client-Side JavaScript

```javascript
// LiveKit room connection
let room = null;
let localParticipant = null;

async function connectToAgent() {
    const url = 'wss://livekit-server.example.com';
    const token = await fetchToken();

    room = new LivekitClient.Room();

    room.on('participantConnected', (participant) => {
        console.log('Agent connected:', participant.identity);
        document.getElementById('agent-status').textContent = '● Connected';
        document.getElementById('agent-status').style.color = '#10b981';
    });

    room.on('trackSubscribed', (track, publication, participant) => {
        if (track.kind === 'audio') {
            const audioElement = track.attach();
            document.body.appendChild(audioElement);
        }
    });

    room.on('dataReceived', (payload, participant) => {
        const message = JSON.parse(new TextDecoder().decode(payload));
        if (message.type === 'mode_change') {
            updateModeDisplay(message.mode);
        }
    });

    await room.connect(url, token);

    // Enable microphone
    await room.localParticipant.setMicrophoneEnabled(true);
}

// Mode switching
document.querySelectorAll('.mode-btn').forEach(btn => {
    btn.addEventListener('click', async () => {
        const mode = btn.dataset.mode;
        await switchMode(mode);
    });
});

async function switchMode(mode) {
    const encoder = new TextEncoder();
    const message = encoder.encode(JSON.stringify({
        action: 'switch_mode',
        mode: mode
    }));

    await room.localParticipant.publishData(message, { reliable: true });
    updateModeDisplay(mode);
}

function updateModeDisplay(mode) {
    const modeNames = {
        'learn': 'Learn Mode',
        'quiz': 'Quiz Mode',
        'teach_back': 'Teach Back Mode'
    };

    const agents = {
        'learn': { name: 'Matthew', image: 'matthew.png' },
        'quiz': { name: 'Alicia', image: 'alicia.png' },
        'teach_back': { name: 'Ken', image: 'ken.png' }
    };

    document.getElementById('current-mode').textContent = `Mode: ${modeNames[mode]}`;
    document.getElementById('agent-name').textContent = agents[mode].name;
    document.getElementById('agent-image').src = agents[mode].image;
}

// Event listeners
document.getElementById('connect-btn').addEventListener('click', connectToAgent);
document.getElementById('disconnect-btn').addEventListener('click', () => {
    if (room) {
        room.disconnect();
        document.getElementById('agent-status').textContent = '● Disconnected';
        document.getElementById('agent-status').style.color = '#ef4444';
    }
});

document.getElementById('mute-btn').addEventListener('click', async () => {
    if (room && room.localParticipant) {
        const enabled = room.localParticipant.isMicrophoneEnabled;
        await room.localParticipant.setMicrophoneEnabled(!enabled);
        document.getElementById('mute-btn').textContent = enabled ? '🔊 Unmute' : '🔇 Mute';
    }
});
```

---

## 8. Deployment Architecture

### 8.1 Infrastructure Components

```
┌─────────────────────────────────────────────┐
│         Cloud Infrastructure (AWS)          │
│                                             │
│  ┌─────────────────────────────────────┐   │
│  │      LiveKit Cloud Server           │   │
│  │  - WebRTC signaling                 │   │
│  │  - Media routing                    │   │
│  └─────────────────────────────────────┘   │
│                                             │
│  ┌─────────────────────────────────────┐   │
│  │    Agent Service (ECS/Fargate)      │   │
│  │  - Python agents                    │   │
│  │  - Docker containers                │   │
│  └─────────────────────────────────────┘   │
│                                             │
│  ┌─────────────────────────────────────┐   │
│  │    Database (RDS/DynamoDB)          │   │
│  │  - User mastery data                │   │
│  │  - Session logs                     │   │
│  └─────────────────────────────────────┘   │
│                                             │
│  ┌─────────────────────────────────────┐   │
│  │    Static Assets (S3 + CloudFront)  │   │
│  │  - Web UI files                     │   │
│  │  - Content JSON                     │   │
│  └─────────────────────────────────────┘   │
└─────────────────────────────────────────────┘

External Services:
- Murf Falcon TTS API
- OpenAI/Anthropic API
```

### 8.2 Docker Configuration

```dockerfile
# Dockerfile for Agent Service
FROM python:3.10-slim

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y \
    gcc \
    && rm -rf /var/lib/apt/lists/*

# Install Python dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY . .

# Environment variables
ENV LIVEKIT_URL=""
ENV LIVEKIT_API_KEY=""
ENV LIVEKIT_API_SECRET=""
ENV MURF_API_KEY=""
ENV OPENAI_API_KEY=""

# Expose port (if needed)
EXPOSE 8080

# Health check
HEALTHCHECK --interval=30s --timeout=3s \
  CMD python -c "import requests; requests.get('http://localhost:8080/health')"

# Run agent
CMD ["python", "main.py"]
```

### 8.3 Docker Compose (Development)

```yaml
version: '3.8'

services:
  agent:
    build: .
    container_name: tutor_agent
    environment:
      - LIVEKIT_URL=${LIVEKIT_URL}
      - LIVEKIT_API_KEY=${LIVEKIT_API_KEY}
      - LIVEKIT_API_SECRET=${LIVEKIT_API_SECRET}
      - MURF_API_KEY=${MURF_API_KEY}
      - OPENAI_API_KEY=${OPENAI_API_KEY}
    volumes:
      - ./tutor_content.json:/app/tutor_content.json
      - ./data:/app/data
    ports:
      - "8080:8080"
    restart: unless-stopped

  database:
    image: postgres:15
    container_name: tutor_db
    environment:
      - POSTGRES_DB=tutor
      - POSTGRES_USER=admin
      - POSTGRES_PASSWORD=${DB_PASSWORD}
    volumes:
      - db_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

volumes:
  db_data:
```

---

## 9. Error Handling Design

### 9.1 Error Categories

```python
class AgentError(Exception):
    """Base exception for agent errors"""
    pass

class HandoffError(AgentError):
    """Error during agent handoff"""
    pass

class TTSError(AgentError):
    """Text-to-speech service error"""
    pass

class STTError(AgentError):
    """Speech-to-text service error"""
    pass

class EvaluationError(AgentError):
    """Error during teach-back evaluation"""
    pass

class ContentError(AgentError):
    """Error loading content"""
    pass
```

### 9.2 Fallback Strategies

```python
class ErrorHandler:
    async def handle_tts_failure(self, text: str):
        """Fallback to basic TTS on Murf failure"""
        try:
            return await murf_tts.synthesize(text)
        except TTSError:
            # Fallback to browser TTS
            logging.warning("Murf TTS failed, using browser fallback")
            return {"use_browser_tts": True, "text": text}

    async def handle_evaluation_failure(self):
        """Fallback to simple scoring on LLM failure"""
        return {
            "score": 50,
            "feedback": "Unable to evaluate fully. Please try again.",
            "use_simple_metrics": True
        }

    async def handle_handoff_failure(self, target_mode: str):
        """Retry handoff or return to coordinator"""
        max_retries = 3
        for attempt in range(max_retries):
            try:
                return await self.retry_handoff(target_mode)
            except HandoffError:
                if attempt == max_retries - 1:
                    return await self.return_to_coordinator()
                await asyncio.sleep(1)
```

---

## 10. Testing Strategy

### 10.1 Unit Tests
```python
import pytest

class TestTeachBackEvaluator:
    def test_score_calculation(self):
        evaluator = TeachBackEvaluator(mock_llm)
        result = evaluator.score(
            reference="Variables store data",
            explanation="A variable holds information"
        )
        assert 0 <= result['score'] <= 100

    def test_missing_points_detection(self):
        # Test that missing key points are identified
        pass

class TestContentLoader:
    def test_load_valid_json(self):
        content = load_concept("variables")
        assert content['id'] == "variables"
        assert 'summary' in content

    def test_handle_missing_concept(self):
        with pytest.raises(ContentError):
            load_concept("nonexistent")
```

### 10.2 Integration Tests
```python
class TestAgentHandoffs:
    async def test_coordinator_to_learn(self):
        # Test handoff from coordinator to learn agent
        pass

    async def test_mode_switching(self):
        # Test switching between all three modes
        pass

    async def test_context_preservation(self):
        # Verify context is maintained across handoffs
        pass
```

### 10.3 End-to-End Tests
```python
class TestFullLearningFlow:
    async def test_complete_cycle(self):
        # Test: Connect -> Learn -> Quiz -> Teach Back -> Disconnect
        pass

    async def test_multiple_concepts(self):
        # Test learning multiple concepts in one session
        pass
```

---

## 11. Performance Optimization

### 11.1 Caching Strategy
```python
from functools import lru_cache
import json

@lru_cache(maxsize=100)
def load_concept(concept_id: str):
    """Cache loaded concepts in memory"""
    with open('tutor_content.json', 'r') as f:
        concepts = json.load(f)
    return next(c for c in concepts if c['id'] == concept_id)

class TTSCache:
    def __init__(self):
        self.cache = {}

    async def get_or_generate(self, text: str, voice: str):
        key = f"{voice}:{text}"
        if key not in self.cache:
            self.cache[key] = await murf_tts.synthesize(text, voice)
        return self.cache[key]
```

### 11.2 Async Operations
```python
import asyncio

async def parallel_operations():
    # Execute multiple API calls concurrently
    tasks = [
        murf_tts.synthesize(text1, "Matthew"),
        llm.complete(prompt),
        db.update_mastery(user_id, concept_id, score)
    ]
    results = await asyncio.gather(*tasks, return_exceptions=True)
    return results
```

### 11.3 Resource Management
```python
class AudioBufferManager:
    def __init__(self, max_buffer_size=5):
        self.buffer = []
        self.max_size = max_buffer_size

    def add_chunk(self, chunk):
        if len(self.buffer) >= self.max_size:
            self.buffer.pop(0)
        self.buffer.append(chunk)

    def clear(self):
        self.buffer.clear()
```

---

## 12. Security Design

### 12.1 API Key Management
```python
import os
from dotenv import load_dotenv

load_dotenv()

class Config:
    MURF_API_KEY = os.getenv('MURF_API_KEY')
    OPENAI_API_KEY = os.getenv('OPENAI_API_KEY')
    LIVEKIT_API_KEY = os.getenv('LIVEKIT_API_KEY')
    LIVEKIT_API_SECRET = os.getenv('LIVEKIT_API_SECRET')

    @classmethod
    def validate(cls):
        required = ['MURF_API_KEY', 'OPENAI_API_KEY', 'LIVEKIT_API_KEY']
        missing = [k for k in required if not getattr(cls, k)]
        if missing:
            raise ValueError(f"Missing required config: {missing}")
```

### 12.2 Data Privacy
```python
import hashlib
import uuid

def anonymize_user_id(email: str) -> str:
    """Convert email to anonymous user ID"""
    return hashlib.sha256(email.encode()).hexdigest()[:16]

def generate_session_id() -> str:
    """Generate unique session identifier"""
    return str(uuid.uuid4())

class DataProtection:
    @staticmethod
    def sanitize_transcript(text: str) -> str:
        """Remove PII from conversation transcripts"""
        # Remove emails, phone numbers, names
        # Implementation details...
        return sanitized_text
```

### 12.3 Rate Limiting
```python
from datetime import datetime, timedelta

class RateLimiter:
    def __init__(self, max_requests=100, window_seconds=3600):
        self.max_requests = max_requests
        self.window = timedelta(seconds=window_seconds)
        self.requests = {}

    def check_limit(self, user_id: str) -> bool:
        now = datetime.now()
        if user_id not in self.requests:
            self.requests[user_id] = []

        # Remove old requests
        self.requests[user_id] = [
            ts for ts in self.requests[user_id]
            if now - ts < self.window
        ]

        if len(self.requests[user_id]) >= self.max_requests:
            return False

        self.requests[user_id].append(now)
        return True
```

---

## 13. Monitoring & Logging

### 13.1 Logging Configuration
```python
import logging
from logging.handlers import RotatingFileHandler

def setup_logging():
    logging.basicConfig(
        level=logging.INFO,
        format='%(asctime)s - %(name)s - %(levelname)s - %(message)s',
        handlers=[
            RotatingFileHandler(
                'agent.log',
                maxBytes=10485760,  # 10MB
                backupCount=5
            ),
            logging.StreamHandler()
        ]
    )

logger = logging.getLogger(__name__)

# Usage
logger.info("User connected to Learn Mode")
logger.warning("TTS API slow response")
logger.error("Agent handoff failed", exc_info=True)
```

### 13.2 Metrics Collection
```python
from prometheus_client import Counter, Histogram

# Define metrics
sessions_total = Counter('sessions_total', 'Total sessions')
mode_switches = Counter('mode_switches', 'Mode switch count', ['from_mode', 'to_mode'])
response_time = Histogram('response_time_seconds', 'Response time')
teach_back_scores = Histogram('teach_back_scores', 'Teach-back scores')

# Track metrics
@response_time.time()
async def handle_request():
    sessions_total.inc()
    # ... processing
```

---

**Document Version:** 1.0  
**Last Updated:** January 24, 2026  
**Prepared by:** Suyash Sahu, Gravity Falls Team
