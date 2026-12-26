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
2. Under **AI assistant access**, tick **Let an AI assistant work in my account** and press **Save**. It is off until you do. The administrator must have allowed it too.
3. Copy **Your link for this sign-in** and add it to your assistant as a connector (MCP, Streamable HTTP, no authentication).
4. Ask the assistant to do something. No password is needed.

The link belongs to this sign-in. It stops when you sign out, after 8 hours at the latest. The next time you sign in you get another link: put it in place of the old address in your AI app.

Add the link as a connector. An assistant that only gets the link as a chat message often cannot use it.

**Keep the link private.** No password is asked, so whoever has the link can use your account until you sign out. If somebody else may have seen it, open **Get a new link** in **My profile**: the old one stops at once. Sign out when the work is done. Never type your password in a chat.

## What an assistant can do
- find real parts, build and change circuits, and copy the [ready examples](tested-examples.html)
- run simulations and read the waveforms
- check ratings, temperatures and noise, and suggest [cooling](gui/cooling.html)
- improve a circuit in rounds: after each run the Studio says what is wrong, which part causes it and what to change, then whether the change helped
- place and route the board, with vias under hot parts

It sees only the projects of your account.

## Check its work
Ask the assistant what it simulated, which values it read and what it did not check. Simulation uses approximate models: it is the first step to building your product safely, before you measure a prototype.
