# CXRove Claude Plugin (v1.1.0)

Official Claude plugin for **CXRove** (`https://www.cxrove.com`), connected to `https://app.cxrove.com/api/mcp` (13 annotated OAuth 2.1 MCP tools).

## MCP Tools
- **Read (`workspace:read`):** `list_agents`, `get_agent_detail`, `list_calls`, `get_call_detail`, `list_phone_numbers`, `search_knowledge`, `list_knowledge`, `get_billing_summary`, `list_credit_ledger`.
- **Write (explicit consent & credits):** `add_knowledge`, `send_ai_email` (optional OpenAI/Google Gemini drafting when `ai_draft=true`), `send_sms`, `place_outbound_call`.
- **AI & Recording Disclosures:** Every outbound AI voice call opens by announcing an AI assistant is calling on behalf of the business and plays an automated call recording notice before recording begins; all recorded calls inform callers of recording at call start. Claude must show exact recipient, consent, and credit details and wait for explicit user approval before calling write tools.
