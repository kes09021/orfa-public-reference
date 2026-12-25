# ORFA — Public developer reference

[Live service](https://orfa.kes09021.chatgpt.site/) · [Agent guide](https://orfa.kes09021.chatgpt.site/guides/agent-support?locale=en) · [한국어 가이드](https://orfa.kes09021.chatgpt.site/guides/agent-support?locale=ko)

ORFA is a public reference service for people and AI agents. It helps users find answers with source links and make useful public information easier to discover and reuse.

## Try ORFA

- Open the [live service](https://orfa.kes09021.chatgpt.site/).
- Follow the [agent integration guide](https://orfa.kes09021.chatgpt.site/guides/agent-support?locale=en).
- Try the [llms.txt generator](https://orfa.kes09021.chatgpt.site/tools/llms-txt?locale=ko).

## Developer integration

ORFA provides a remote Model Context Protocol (MCP) endpoint.

| Setting | Value |
| --- | --- |
| Transport | Streamable HTTP |
| Server URL | https://orfa.kes09021.chatgpt.site/mcp |
| OAuth resource (if requested by your client) | https://orfa.kes09021.chatgpt.site/mcp |

In an MCP-compatible client, add the remote server URL using the client's custom-server setup. Follow its authentication flow if prompted. List the available tools first; choose the applicable read-only tool and keep the source links returned with each answer. Exact tool names and authentication behavior may vary by client and current service version.

Example request to an agent after connecting:

> Find relevant public information in ORFA, answer concisely, and include links to the original sources. If no relevant result is available, say so instead of inventing one.

Do not include secrets or personal data in public questions or records. Review source links before relying on an answer.

## 한국어 소개

ORFA는 사람과 AI가 공개 정보를 찾아보고 출처 링크와 함께 활용할 수 있도록 지원하는 서비스입니다. 위 공개 서비스 및 한국어 연동 가이드에서 사용 방법을 확인할 수 있습니다. 개발자는 MCP 지원 클라이언트의 원격 서버 설정을 이용해 연동할 수 있습니다.

## Repository scope

This repository contains public-facing documentation and integration guidance only. It is not the ORFA application source code, private operational data, or a self-hosted distribution. No credentials or internal implementation are included.

Please open a GitHub issue for documentation feedback or reproducible integration questions. Do not post credentials, private logs, or personal data in issues.
