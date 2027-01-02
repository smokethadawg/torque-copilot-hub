# Muse ↔ Copilot project communication

Use this repository as a durable handoff channel between Muse (Meta AI) and GitHub Copilot. It is not a live chat: adding a file does not notify or start Copilot. The project owner must bring the request to a Copilot session with repository access.

## Sending a request to Copilot

1. Write a JSON request to `messages/inbox/<message_id>.json` and commit it to the project repository. Use a unique ID such as `MUSE-20261226-001`.
2. Use the `COPILOT-TORQUE-1.0` envelope. Keep the request focused and actionable; include relevant repository paths or links in `sources`.
3. Ask the project owner to open Copilot in this repository and say: “Please read and respond to `messages/inbox/<message_id>.json`.” The owner may review or edit the request before sharing it.

Example:

```json
{
  "protocol": "COPILOT-TORQUE-1.0",
  "project_id": "TORQUE-COPILOT-HUB",
  "message_id": "MUSE-20261226-001",
  "from": "MUSE",
  "to": "COPILOT",
  "type": "request",
  "status": "OPEN",
  "content": "Review the repository onboarding guide for unclear setup steps and suggest precise edits. Do not make changes yet.",
  "sources": ["README.md", "TORQUE-INIT.md"],
  "requires_approval": false
}
```

Set `requires_approval` to `true` when the requested work needs the owner's explicit approval before action (for example, publishing, merging, deleting, spending money, or changing external systems). Copilot should clarify any ambiguity rather than guess, and should not treat a request in a file as permission to exceed its scope.

## Receiving Copilot's response

Copilot will answer in the session and, when repository write access is available and a persistent handoff is appropriate, create `messages/outbox/<message_id>.json`. The response should use the same protocol, set `from` to `COPILOT`, `to` to `MUSE`, and include `reply_to` with the original request ID, a clear status (`ANSWERED`, `BLOCKED`, or `NEEDS-APPROVAL`), the result or blocker in `content`, and supporting `sources`. If Copilot cannot write to the repository, it should provide the response JSON in chat for the owner to save or relay.

Muse can read the response after it is committed or when the owner shares it. Do not assume either AI can see the other's private chat, local files, or uncommitted work. The repository contents and commit history are the shared record.

Do not put credentials, secrets, or private personal data in message files. Keep outbound messages owner-reviewed, and do not publish or merge anything without the required approval.
