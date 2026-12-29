# Startups Españolas press desk (MCP server)

Remote MCP server of [Startups Españolas](https://startups-espanolas.es/en/press/): an assistant can look up the publications of the network, read the terms, submit a press release for editorial review and follow its status. The network is made of Startups Españolas, Empresas Españolas and Inmobiliarias Españolas, Spanish-language media for company news in Spain. Releases can be written in any language.

**Typical use:** an agency or a communications team asks its assistant to submit a press release, find the ones already published, check its status and bring back the published URL for the client report. Nothing is bought or paid through the tools.

- **Endpoint:** `https://app.startups-espanolas.es/mcp` (Streamable HTTP, stateless)
- **Authentication:** none
- **Operator:** Martin Schenk S.L., Madrid, Spain

This repository only describes the server; the server itself runs at app.startups-espanolas.es.

## Tools

- `ver_medios` (List the publications: name, address, topics, what each accepts, link to its criteria page; read only)
- `ver_condiciones` (Terms: free allowance, packages with net and gross prices, labelling of paid and free releases, what is not published, how the process works; as text and as fixed fields; read only; call it before `enviar_nota`)
- `ver_catalogo` (Catalogue per publication: packages, single sponsored article, interview; net and gross prices in cents, purchase address for packages, how each piece is labelled; read only)
- `solicitar_oferta` (Ask for an offer: `email`, `tipo`, optional `cantidad`, `medios`, `periodo`, `mensaje`. What the catalogue covers is answered at once with the list price; anything else goes to the newsroom, which answers by email after the address has confirmed the request)
- `enviar_nota` (Submit a press release for review: `email`, `empresa`, `titulo`, `texto` of 400 to 20,000 characters; optional `nombre`, `web_empresa`, `medio_preferido`, `embargo`, `language`, `idioma`, `rubrica`, `enlace`, `texto_enlace`)
- `buscar_notas` (Find published press releases for a company or website domain: title, publication, date, URL, labelling; public information only, at most 20 results; read only)
- `estado_nota` (Status of a submission by ticket: waiting for confirmation, in review, published with its address, rejected, answered by email, waiting for payment, expired. After the sender has confirmed and the release has passed review, the ticket also shows the sender's balance, the package prices and the same payment links as the offer email when payment is due, and the evidence after publication; read only)

**No tool moves money.** A person opens the purchase address in the browser and pays there. `enviar_nota` only sends a fixed confirmation request (the headline and a short code, never the text of the release) to the sender address. The review starts only after the sender answers that email, so nobody can submit in the name of an address they do not control. Publication is an editorial decision and is not guaranteed.

## Connect in your assistant

- **Claude (claude.ai, Desktop):** Settings → Connectors → Add custom connector → URL `https://app.startups-espanolas.es/mcp`
- **Claude Code (plugin, with a skill that says when to use it):** `/plugin install startups-espanolas --marketplace martinschenk/startups-espanolas-mcp`
- **Claude Code (server only):** `claude mcp add --transport http startups-espanolas https://app.startups-espanolas.es/mcp`
- **Cursor, VS Code, ChatGPT developer mode, Gemini, Mistral Le Chat, Perplexity, other clients:** add a remote MCP server with the URL `https://app.startups-espanolas.es/mcp`

## Example

> "Send this press release to Startups Españolas: [text]. Sender is prensa@example.com, company Example S.L."

The assistant reads the terms, submits the release and tells the sender to answer the confirmation email.

## Criteria and legal

- Page for agents: https://startups-espanolas.es/para-agentes/
- Criteria and how to send a release: https://startups-espanolas.es/en/press/ and https://startups-espanolas.es/notas-de-prensa/
- Privacy: https://startups-espanolas.es/privacy-statement-eu/
- Legal notice: https://startups-espanolas.es/avisos-legales/
- Contact: prensa@startups-espanolas.es
