### Fixed

- **An MCP client that cancels a call now stops its run.** The request's cancellation reaches the command, so a
  call the client gave up on no longer holds the session's queue until its deadline, and later calls stop waiting
  behind it. A connection the session opens after the call ended is closed instead of kept. `mcp serve --http`
  treats a client that hangs up before the answer as a cancellation. The same holds for the app server, the bot
  server and the all-profiles proxy, which now forwards a cancellation to its child.
