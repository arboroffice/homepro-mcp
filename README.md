# HomePro

Home records, price ranges, quotes and booking for homeowners, used from an AI assistant.

HomePro keeps the record of a house in one place: the equipment, the service history, documents, warranties and reminders. Connected to an AI assistant, a homeowner can ask about the house in plain words, get a general price range for a job, request a quote from the area pro, or book an open time. Anything that books a time, messages a pro or changes the record is read back first and waits for a clear yes.

HomePro is a hosted service. This repository holds only the connection files. There is no source code here, and nothing to install or run.

## Server

    https://www.thehomeproai.com/api/mcp

Streamable HTTP. Sign in with OAuth 2.1 (PKCE, dynamic client registration). The homeowner picks the home and chooses whether the assistant may make changes. Use the `www` address, because the bare domain redirects.

You need a free HomePro account and a home in the app.

## Add it to your assistant

Step by step pages for ChatGPT, Claude, Gemini and others are at https://www.thehomeproai.com/app/connect

Cursor and other clients that read a `.mcp.json` file can use the one in this repository:

```json
{
  "mcpServers": {
    "homepro": {
      "url": "https://www.thehomeproai.com/api/mcp"
    }
  }
}
```

## Try asking

- What's the model of my water heater, and when was it put in?
- What's due on my house this month?
- Add our new dishwasher: Bosch, put in last week.
- How much does a furnace tune-up usually cost?
- Find a plumber who can come this week, and book it.
- Log that the gutters were cleaned today for $180.

## Good to know

- Price ranges are estimates and not quotes.
- Paying happens on a HomePro page the homeowner opens, never inside the chat.
- Booking a pro depends on local pros who apply and are approved city by city. HomePro starts in Acadiana, Louisiana.
- The homeowner can disconnect the assistant at any time on the Connect your AI page.

## Links

- Website: https://www.thehomeproai.com
- Setup page: https://www.thehomeproai.com/app/connect
- Plain-text docs for assistants: https://www.thehomeproai.com/llms.txt
- Privacy policy: https://www.thehomeproai.com/privacy
- Terms: https://www.thehomeproai.com/terms
- Support: support@thehomeproai.com
- This repository: https://github.com/arboroffice/homepro-mcp

## License

The files in this repository are MIT licensed. The HomePro service is covered by its own terms.
