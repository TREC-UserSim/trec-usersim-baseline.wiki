{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://example.org/schemas/run.schema.json",
  "title": "Workshop Conversational Agent Run",
  "type": "object",
  "required": ["run_id", "agents", "scenarios", "conversations"],
  "properties": {
    "run_id": {
      "type": "string",
      "description": "Unique identifier for the run"
    },
    "created_at": {
      "type": "string",
      "format": "date-time"
    },
    "agents": {
      "type": "array",
      "description": "Conversational agents used in the run",
      "items": {
        "type": "object",
        "required": ["agent_id", "model"],
        "properties": {
          "agent_id": {
            "type": "string"
          },
          "model": {
            "type": "string",
            "description": "Underlying backbone model"
          },
          "version": {
            "type": "string"
          },
          "parameters": {
            "type": "object",
            "additionalProperties": true
          }
        }
      }
    },
    "scenarios": {
      "type": "array",
      "description": "Dataset search scenarios",
      "items": {
        "type": "object",
        "required": ["scenario_id", "description"],
        "properties": {
          "scenario_id": {
            "type": "string"
          },
          "title": {
            "type": "string"
          },
          "description": {
            "type": "string"
          }
        }
      }
    },
    "conversations": {
      "type": "array",
      "description": "All conversations executed during the run",
      "items": {
        "type": "object",
        "required": [
          "conversation_id",
          "agent_id",
          "scenario_id",
          "turns"
        ],
        "properties": {
          "conversation_id": {
            "type": "string"
          },
          "agent_id": {
            "type": "string"
          },
          "scenario_id": {
            "type": "string"
          },
          "status": {
            "type": "string",
            "enum": ["completed", "max_turns_reached", "terminated_by_simulator"]
          },
          "max_turns": {
            "type": "integer",
            "minimum": 1
          },
          "turns": {
            "type": "array",
            "items": {
              "type": "object",
              "required": ["turn_id", "speaker", "utterance"],
              "properties": {
                "turn_id": {
                  "type": "integer",
                  "minimum": 1
                },
                "participant": {
                  "type": "string",
                  "enum": ["agent", "user_simulator"]
                },
                "utterance": {
                  "type": "string"
                },
                "timestamp": {
                  "type": "string",
                  "format": "date-time"
                }
              }
            }
          }
        }
      }
    }
  }
}