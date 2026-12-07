<img src="./header.svg" alt="Shriyam Gera, software engineer: web, mobile and small fine-tuned models" width="100%">

I build web and mobile apps, write the tests that keep them working, and train small AI models to do one job well.
I'm a software engineer at Belzabar in Delhi, India. Before that I shipped React and React Native apps at three startups.

**Open to** software engineering roles: full-stack, mobile, QA automation or applied AI. Remote, or on-site in Delhi NCR.

[Portfolio](https://shriyamgera.vercel.app) · [LinkedIn](https://linkedin.com/in/shriyamgera) · [Email](mailto:shriyamgeraworks@gmail.com) · [LeetCode](https://leetcode.com/shriyamgera)

## Projects

### [GKod](https://github.com/shriyamgera/gkod): words to 3D-printable parts

Type "a phone stand, 80 mm wide", or upload a sketch or photo, and get a part you can print, as editable OpenSCAD code.

- Fine-tuned **Qwen2.5-Coder-1.5B** with LoRA on a 16 GB MacBook, using Apple MLX.
- On a 400-prompt held-out set, exactly-right parts went from **10% to 24.5%** and printable parts from **40% to 82.5%**.
- Trained only on examples made by a program and checked by a compiler. No AI-written training data.
- The site compiles the code in the browser (WebAssembly), shows it in 3D, runs print checks and slices it for the printer.
  Behind it: RAG on PostgreSQL/pgvector, an MCP server, Docker and GitHub Actions.

[**Try it live**](https://shriyamgera.github.io/gkod/) · `Python` `MLX` `FastAPI` `PostgreSQL` `React` `TypeScript`

### [SpaceKeeper](https://github.com/shriyamgera/spacekeeper): a Mac clean-up app that stays offline

Finds what is wasting space on a Mac and clears it safely. It cuts off its own internet access when it starts, and its
AI runs on the Mac itself. Open source (MIT).

`Swift` `SwiftUI` `Apple Foundation Models`

### [Screw Rescue](https://shriyamgera.github.io/screw-rescue-play/): a puzzle game you can play in the browser

A 2D Unity puzzle game with 1,000 levels, each one proven winnable by a solver. Bombs, ice and ropes. The first 40 levels
run on the web.

[**Play it**](https://shriyamgera.github.io/screw-rescue-play/) · `Unity 6` `C#` `NUnit` `WebGL`

## Work

**Belzabar** · Software Engineer (Dev & QA) · Feb 2025 – now<br>
Backend logic for a visual code-flow platform, UI and API test automation (Playwright, Postman, Mabl), and reusable
Claude Code skills that take repetitive work off the team.

**Escapekar** · React Developer · Dec 2024 – Mar 2025<br>
Built an AI itinerary generator and the hotels and activities sections. Cut page load time by over 30%.

**Mintworxs** · React Native Developer · Aug 2023 – Sep 2024<br>
Built a point-of-sale app (transactions, inventory) in React Native, MobX and TypeScript.

**ChatBucks** · React Native Developer · Apr 2023 – Aug 2023<br>
UI screens, bug fixes and API integrations.

B.Tech in Computer Science and Engineering (Data Science), Galgotias College, 2025.

## Tools

<img src="https://skillicons.dev/icons?i=react,nextjs,ts,nodejs,python,fastapi,postgres,docker,githubactions,tailwind,unity,cs&perline=12" alt="React, Next.js, TypeScript, Node.js, Python, FastAPI, PostgreSQL, Docker, GitHub Actions, Tailwind, Unity, C#">

| Area | Tools |
|---|---|
| **Web and mobile** | React, Next.js, React Native, TypeScript, Node.js, Redux, MobX, Tailwind CSS |
| **Testing** | Playwright, Postman, Mabl |
| **AI** | LoRA fine-tuning, Apple MLX, RAG, pgvector, LLM evaluation, MCP |
| **Backend and tools** | FastAPI, PostgreSQL, Docker, GitHub Actions, Git, Vercel |
| **Games** | Unity, C# |
