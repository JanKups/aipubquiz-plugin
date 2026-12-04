# AI Pubquiz plugin

Make, edit and host pub quizzes from your chat.

[AI Pubquiz](https://www.aipubquiz.com) turns a topic or your own text into a ready-to-host pub quiz: rounds of questions with answers, fun facts and pictures, saved in your AI Pubquiz account. This repository holds the plugin manifest that points an assistant at the hosted AI Pubquiz MCP server. There is no code to run here.

## Connect

| | |
| --- | --- |
| Server URL | `https://www.aipubquiz.com/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth, on the AI Pubquiz consent screen |

Add the server URL as a custom connector or MCP server in your assistant, then sign in when asked. A free account is created the first time you sign in. Step-by-step instructions per assistant: [aipubquiz.com/assistants](https://www.aipubquiz.com/assistants).

## Things to ask

- Make a pub quiz about 90s films.
- Turn this article into a 10-question quiz. (paste the text)
- List my quizzes.
- Swap question 3 in my 90s films quiz for something easier.
- Host my 90s films quiz live tonight.

## Tools

| Tool | What it does |
| --- | --- |
| `build_quiz` | Builds a quiz from a topic. Builds take a while: it answers "still building" and is called again with the same arguments. |
| `quiz_from_material` | Builds a quiz from pasted text. |
| `list_my_quizzes` | Lists your quizzes. |
| `get_quiz` | Shows one quiz: a summary on a free account, the full questions and answers with a plan. |
| `edit_quiz` | Renames a quiz or changes its questions. |
| `host_quiz` | Starts a live game and returns a host link and a join code for the room. |
| `account_status` | Says whether your account has a plan. |

No tool can pay, change billing, or delete quizzes or your account. The assistant only reaches your own quizzes.

## Files

- `plugin.json`: plugin name, description and links.
- `mcp.json`: the MCP server entry.

## Privacy, terms and support

- Privacy: [aipubquiz.com/legal/privacy#assistants](https://www.aipubquiz.com/legal/privacy#assistants)
- Terms: [aipubquiz.com/legal/terms](https://www.aipubquiz.com/legal/terms)
- Support: support@aipubquiz.com

To disconnect, choose Disconnect under Connected apps on your AI Pubquiz profile.
