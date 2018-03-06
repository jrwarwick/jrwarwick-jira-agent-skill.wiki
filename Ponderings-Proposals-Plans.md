
alternative/fallback environment variables:
* export JIRA_USER=username
* export JIRA_PASSWORD=secretpassword
* export JIRA_SERVER_URL=

alternative/fallback for people who do not want to put passwords into home.mycroft.ai AND do not want do ssh into mycroft and edit files.

convert to decorator notation for handlers in __init__.py

increase contextual awareness with api features.

workflow awareness.

multiple projects awareness, possibly only serving one, but allow to "transfer" ticket out to other project (scenario: someone files a bug on the wrong project)

Compatibility with JIRA's "cloud"/hosted-instance service offering. This would impact/require at least auth and probably project handling.