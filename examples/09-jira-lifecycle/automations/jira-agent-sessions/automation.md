---
triggers:
  - provider: jira
    event: agent_session_created
    filter:
      project_keys: [DEMO]
---
A Jira agent session was delegated to this factory. The session's issue is the
work item: read it and start the lifecycle at the requirements stage, following
the stages and gates in your instructions. Post stage status and artifact links
back to the Jira issue so the requester can follow along in Jira.
