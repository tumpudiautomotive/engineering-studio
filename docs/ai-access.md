# AI access

There are three ways to use Engineering Studio with an AI assistant. They all start at https://studio.tumpudi.in.

## Ask any AI to guide you, without an account
Paste this into the AI chat you use:

```
Read https://studio.tumpudi.in/docs/how-to-use.md and guide me through Engineering Studio, one step at a time.
```

If your AI cannot open web pages, open that address yourself, copy the text and paste it into the chat.

## Read the documentation, without an account
All pages under https://studio.tumpudi.in/docs/ are open. An assistant can start with the [index for AI](llms.txt), the [full text](llms-full.txt) or the [catalogue](catalog.json). Ask it to explain a part, its pins and units, or how to wire a circuit.

## Work in the Studio, with your account
Accounts are made by an administrator during the beta. With an account, an assistant can build a circuit, run it, check it and lay out the board, while you watch in the Studio.

1. Sign in at https://studio.tumpudi.in/login and open **My profile**.
2. Under **AI assistant access**, tick **Allow an AI assistant to use my account** and press **Save**. It is off until you do. The administrator must have allowed it too.
3. Copy your personal link and add it to your assistant as a connector (MCP, Streamable HTTP, no further sign-in).

The link is like a password. Anyone who has it can open and change your projects. Do not share it. If it gets out, take the tick away in **My profile** and press **Save**: that stops all access at once. Then ask the administrator for a new link.

## What an assistant can do
- find real parts, build and change circuits, and copy the [ready examples](tested-examples.html)
- run simulations and read the waveforms
- check ratings, temperatures and noise, and suggest [cooling](gui/cooling.html)
- place and route the board, with vias under hot parts

It sees only the projects of your account.

## Check its work
Ask the assistant what it simulated, which values it read and what it did not check. Simulation uses approximate models: it is the first step to building your product safely, before you measure a prototype.
