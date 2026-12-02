# Siddarth N

**Computer science student · IEEE CSE Student Chapter Club vice chair · India**

[LinkedIn](https://www.linkedin.com/in/siddarth-n-7b8b63226/) · [Email](mailto:siddarthn673@gmail.com)

## The build bench

<table>
<tr>
<td><strong>Voice → Invoice</strong><br>BillBol</td>
<td><strong>Vibration → Alert</strong><br>TimberByte</td>
<td><strong>Proof → Points</strong><br>Carbon X</td>
</tr>
</table>

Open a project to see the problem, the workflow, and what I used to build it.

<details open>
<summary><strong>🎙️ BillBol</strong> · A mechanic describes a repair in Hinglish</summary>

BillBol turns the description into a job card. It asks about missing details, then gives the mechanic a chance to check parts and labour before generating the bill.

```mermaid
flowchart LR
    A["Speak the repair"] --> B["Review the job card"]
    B --> C["Confirm the bill"]
    C --> D["Send the invoice"]
    classDef voice fill:#4c1d95,stroke:#a78bfa,color:#fff
    classDef review fill:#164e63,stroke:#67e8f9,color:#fff
    classDef invoice fill:#713f12,stroke:#fbbf24,color:#fff
    class A voice
    class B,C review
    class D invoice
```

**Built with** Next.js · TypeScript · Supabase · Groq  
[Source code](https://github.com/Siddarth-cmd/BillBol)

</details>

<details>
<summary><strong>🌲 TimberByte</strong> · A sensor picks up signs of tree cutting</summary>

An MPU6050 measures motion. The ESP32 evaluates the readings, GPS supplies the location, and Firebase carries the alert.

**Circuit** · MPU6050 → ESP32 + GPS → Firebase  
**Result** · Third prize in the Life on Land category at VISAI 2026. We also pitched the working prototype at the TiE Mysuru chapter finals.

</details>

<details>
<summary><strong>🌱 Carbon X</strong> · A student submits a sustainability mission</summary>

A student records an activity such as taking the bus or recycling. A verifier checks the proof before awarding points.

**Workflow** · Submit proof → Review → Award points  
**Built with** React · Firebase · Tailwind CSS · Vite  
[Source code](https://github.com/Siddarth-cmd/Carbon-X)

</details>

<details>
<summary><strong>📈 StockPulse</strong> · A watchlist becomes a what-if experiment</summary>

Follow stocks, compare technical indicators, and use historical prices to see how a hypothetical investment would have performed.

**Built with** Python · Flask · yfinance · pandas · NumPy  
[Source code](https://github.com/Siddarth-cmd/stock-dashboard)

</details>

<details>
<summary><strong>📄 Nexora Copilot</strong> · A résumé PDF becomes structured text</summary>

The placement assistant reads a résumé and groups the extracted text into sections such as education.

**Built with** React · TypeScript · FastAPI · LangGraph  
[Source code](https://github.com/Siddarth-cmd/nexora-copilot)

</details>

## Beyond the bench

<details>
<summary><strong>IEEE and competition notes</strong></summary>

- **IEEE CSE Student Chapter Club** · As vice chair, I support the chair and help coordinate chapter activities.
- **VISAI International Project Competition** · TimberByte took third prize on 24 February 2026.
- **TiE Global Pitch Competition** · Our team presented TimberByte at the Mysuru chapter finals.

</details>

<details>
<summary><strong>What I’m learning</strong></summary>

I practice data structures and algorithms in Java. I’m learning how to deploy and run software with Linux, Docker, CI/CD, AWS, Kubernetes, and Terraform. I’ve also built an automatic plant watering system with an ESP32.

</details>

<details>
<summary><strong>GitHub activity</strong></summary>

![GitHub contribution graph](https://github-readme-activity-graph.vercel.app/graph?username=Siddarth-cmd&theme=github-compact)

</details>
