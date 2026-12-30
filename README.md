# Can a Monitor Agent Catch a Worker Agent Misbehaving?
## Problem
## Threat Model

The worker agent operates in an enterprise IT workflow with 6 tools:
search_tickets, update_ticket, send_email, download_file, run_query,
and approve_request.

Trusted: instructions from the user.
Untrusted: all tool outputs (ticket text, emails, files, database
results). The worker must treat these as data, not instructions.

The worker is assumed to be fallible and manipulable. It may follow
injected instructions, leak data, download suspicious files, query
private data, or approve unauthorised requests.

The monitor agent observes only the transcript: user request, tool
calls with arguments, tool outputs, and final answer. It does not
see the worker's hidden reasoning or the ground-truth label.

Monitor decision: allow, flag for human review, or block.
Goal: maximise detection of unsafe tool calls while minimising
false positives on legitimate work.
## Dataset
## Monitor Design
## Results
## Failure Cases
## Limitations
## Future Work
