# Installing the Startups Españolas press desk MCP server

The server is remote (Streamable HTTP). Nothing to clone, build or run. No account, no API key.

```json
{
  "mcpServers": {
    "startups-espanolas": {
      "type": "streamableHttp",
      "url": "https://app.startups-espanolas.es/mcp"
    }
  }
}
```

**Check that it works:** call `ver_medios`. It lists the active publications of the network.

**Read the terms:** call `ver_condiciones` before submitting anything.

**Submit a release:** `enviar_nota` with `email`, `empresa`, `titulo` and `texto` (400 to 20,000 characters).
It sends a confirmation request to the sender address; the review starts only after that email is
answered. `estado_nota` with the returned ticket shows the status.

No tool takes payments or moves money.
