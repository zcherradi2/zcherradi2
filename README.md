# Zakariae Cherradi

**AI / ML software engineer** · Tangier, Morocco

I build the model and the software around it: Python and PyTorch for the machine learning, C#/.NET and Angular for the systems it has to live in.

Currently a full-stack developer at FoliaTech (Nov 2023 –), where I built the **invoice extraction pipeline**: an OCR + LLM system that pulls header fields and line items out of French construction invoices at **0.885 field-weighted accuracy** on held-out documents, plus the line-detection classifier behind it — trained on 203 annotated documents, it cut LLM calls per document by roughly 65%.

## What I am building now

**Computah** — a Windows AI desktop agent in C# 13 / .NET 10 / WPF. A hotkey captures the screen and the app under the pointer, sends it to an LLM coding agent, and lets the answer act: point at things, frame them, open a file at the exact line, drive the mouse and keyboard through `SendInput`. Local speech-to-text with whisper.cpp, remote control over a Telegram bot, and a safety layer that risk-scores every shell command and logs every action.

48 C# source files, ~13,100 lines, **141 xUnit tests**. The repository is private while I finish the release — ask me for a walkthrough.

**[Watch the 40-second demo](https://zcherradi2.github.io/assets/computah-demo.mp4)** - or read the [five-minute walkthrough](https://github.com/zcherradi2/Computah/blob/master/docs/DEMO.md) script.

## Repositories worth a look

| Repository | What it is |
|---|---|
| [StoreManagement](https://github.com/zcherradi2/StoreManagement) | Laravel API + Next.js 15 dashboard for retail inventory and documents |
| [LinodeApiManager](https://github.com/zcherradi2/LinodeApiManager) | Flask wrapper over Linode's REST API v4, with a PHP panel and a systemd setup |
| [personal-python-module](https://github.com/zcherradi2/personal-python-module) | pip-installable helpers I stopped rewriting: thread pools, shared counters, file writers |
| [EngDetector](https://github.com/zcherradi2/EngDetector) | English detection from a letter-frequency table and a Beta fit — no model, no corpus |
| [emailBird](https://github.com/zcherradi2/emailBird) | SMTP account, template and status manager in plain Python |

## Tools I reach for

`Python` `PyTorch` `scikit-learn` `pandas` `Hugging Face Transformers` `PEFT / LoRA` `docTR` `C#` `.NET` `ASP.NET Core` `Entity Framework` `Angular` `TypeScript` `SQL Server` `SQLite` `Docker` `CI/CD` `Git` `Linux` `Playwright`

## Elsewhere

- Selected work — [github.com/zcherradi2/showcase](https://github.com/zcherradi2/showcase) (each project in one line)
- Site — [zcherradi2.github.io](https://zcherradi2.github.io)
- Invoice extraction, measured on two documents — [case study](https://zcherradi2.github.io/case-study.html)
- LinkedIn — [linkedin.com/in/zcherradi](https://www.linkedin.com/in/zcherradi)
- Email — zcherradi2@gmail.com


