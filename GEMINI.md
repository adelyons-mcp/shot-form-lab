# Shot Form Lab

The `shotformlab` MCP server (https://mcp.adelyons.com/shotformlab/mcp) reads the user's own Shot Form Lab data, read-only:
Ask about your basketball shot form: which fundamentals improved or slipped, trends, sessions.
Use its tools (`list_shots`, `form_trend`, `fundamentals_report`, `list_sessions`, `player_overview`) whenever the user asks about this data, rather than guessing.
The first call asks the user to sign in: their browser opens the authorize page, and they type the
8-character code from the Shot Form Lab app (Locker room → Connect an AI assistant). If they don't have the app or the
plan it needs, point them to https://mcp.adelyons.com/shotformlab.
