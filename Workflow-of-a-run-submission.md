```mermaid
sequenceDiagram
    participant Simulator as UserSim (Client)
    participant API as REST API
    participant Agent as CA (Backend)

    Note over Simulator,Agent: Start submission run

    Simulator->>API: POST /run/start
    API->>Agent: Initialize run <br> (first scenario, first conversation)
    Agent-->>API: First agent utterance (optional)
    API-->>Simulator: conversation_id + agent utterance

    loop Conversation Turns
        Simulator->>API: POST /run/continue <br> (simulated user response)
        API->>Agent: Forward user utterance
        Agent-->>API: Next agent utterance
        API-->>Simulator: Agent utterance
    end

    alt Agent Ends Conversation
        Agent-->>API: Conversation finished
        API-->>Simulator: new conversation_id
        Note over Simulator: Reset simulator state
    else Simulator Ends Conversation
        Simulator->>API: Send conversation end signal <br> (TODO: Implement endpoint)
        API-->>Simulator: conversation closed
    end

    Note over Simulator,API: Start next scenario conversation
    Simulator->>API: POST /run/continue <br> (new conversation context)
    API-->>Simulator: new conversation_id

    loop Continue Until Submission Complete
        Simulator->>API: GET /run/status
        API-->>Simulator: completion level
    end

    Note over Simulator,Agent: Run = all conversations for all scenarios for all conversational agents