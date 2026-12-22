<h1 align="center">Localai - Offline LLM Runtime on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat&labelColor=24292e" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-f59e0b?style=flat&labelColor=24292e" alt="Release 2026"></p>

<p align="center"><i>Localai, offline language models, local inference, chat and embeddings API, Windows</i></p>

<p align="center"><img src="./assets/cover.png" alt="Localai on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">✅ Download for Windows 10/11</h2>

<p align="center">
  <a href="https://hucollins48.github.io/localai/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A systems engineer at a small research lab who has run Localai for about fourteen months on a Windows workstation. Daily work is classification, retrieval experiments, and throwing quick prompts at local models without shipping data to a hosted endpoint.

## Opening question
​
> Q: What does a normal day with Localai actually look like for you?

Most mornings start with a single `localai serve` process in a terminal, then a script that calls the chat endpoint. I keep two models loaded, a small one for fast classification and a larger one for the real questions. The bundled loader handles the memory limits, so I don't babysit VRAM.

## On the workflow

> Q: How do you start a new project in Localai?

I copy the sample config and set the model directory in `localai.yaml`, then start the runtime against that file. The model loader panel in the tray app tells me whether a checkpoint fits in available memory before I commit. That check saves me from loading a model that would spill to shared memory halfway through.

> Q: What does the middle of a session look like?
​
Lots of terminal. I hit the chat endpoint with curl or a small Python client, and when numbers matter I use the embeddings endpoint to score retrieval candidates. Switching models means editing one field and restarting the server, which takes seconds rather than a full session teardown.

> Q: And when you finish or hand something off?

I stop the server, then write the exact model file, quantisation, and context size into a plain text file beside the project. The embeddings cache goes in the same folder so a colleague can regenerate the same vectors. That handoff note has caught more silent differences than any export button would.

## Hot takes
​
| Topic | Hot take |
| --- | --- |
| Quantisation | worth learning early |
| Context size | best kept at defaults |
| Model swapping | overrated mid-session |
| GPU offload | tune once, forget it |
| Embeddings cache | underused and worth it |

## Closing question

> Q: What would you tell someone starting with Localai today?

Set the model directory and one model path in `localai.yaml` on day one, and resist adding a second model until the first is boring. The single-model habit keeps memory pressure predictable and makes every bug you hit reproducible in a way a crowded config never is.

## Notes

Localai is in active development and is not affiliated with the model vendors whose weights it loads. Model licences remain with their publishers. Behaviour of endpoints and configuration fields should be checked against the documentation for the specific release you run.

<!-- m:ae8b9a9bce -->
