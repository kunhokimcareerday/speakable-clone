# Speakable Clone

## 규칙
- md 파일을 터미널에 표시할 때는 `glow`를 사용한다. (`cat`이나 `less` 대신)
  ```bash
  glow docs/파일.md
  ```

- 웹페이지 브라우징/자동화 시 → Playwright MCP 도구 사용 (`mcp__playwright__playwright_navigate`, `mcp__playwright__playwright_screenshot` 등)
- 단순 URL 열기 → `open 'https://...'` (macOS 기본 브라우저)
