# MasterKey-API

MasterKey-API is one place to connect your tools, give each app its own API key, and watch every call live. It powers NickBot 1.0 and the WebHub Apps family, and other businesses can sign up to use it for their own apps.

Created by **Nicolas Zapater-Lamadrid** for [WebHub Apps](https://webhubapps.com/).

> **Status:** clickable prototype. Logins, calls and earnings are simulated until the real build.

## About

MasterKey-API is the connection layer for WebHub Apps. Normally, every new app needs its own logins and keys for GitHub, Supabase, Stripe, the AI assistants and more. With MasterKey-API, each tool is connected once. Every app then gets a single key that opens only the tools it's allowed to use.

## Main screens

- **Live calls:** a universe where apps, tools and NickBot are planets, and calls flow between them in real time. It shows total calls, speed, success rate and the path of each call, and is designed with billions of calls in mind.
- **Integrations:** login buttons for services like GitHub, Vercel, Supabase, Stripe, Google, Facebook and Apple, and secure key connections for AI assistants like OpenAI, Claude and Gemini.
- **Apps:** connect an app, choose its tools and set a daily limit.
- **API keys:** generate, copy, rotate or revoke keys. Revoking an app's only key stops its calls right away.

## How a call works

1. An app sends a request with its key.
2. MasterKey-API checks the key and the limit.
3. It finds the right tool and returns the answer.
4. It records the call.

If one AI goes offline, another can cover for it.

## NickBot's role

NickBot is one part of the system, not its ruler. He helps calls find their path, and he relies on the other tools to think, remember, write code and stay online. Over time, he will automate more of the work across all the apps.

## Who it's for

The WebHub Apps team uses it internally, and customers use it as SaaS. Each customer has a private workspace with its own tools, apps, keys and usage.

## Try the prototype

Download [`Prototypes/Prototype-1.html`](Prototypes/Prototype-1.html) and open it in a browser. It is one self-contained file, with nothing to install.

## Author

**Nicolas Zapater-Lamadrid** (Nick Zapater) is the creator of MasterKey-API, NickBot and WebHub Apps.

- Website: [webhubapps.com](https://webhubapps.com/)
- GitHub: [@nickz872](https://github.com/nickz872)

The prototype was designed by Nicolas Zapater-Lamadrid in collaboration with Claude, by Anthropic.

## License

Apache License 2.0. See [LICENSE](LICENSE).
