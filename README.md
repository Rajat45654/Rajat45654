# Hey, I'm Rajat Malik 👋

I'm a B.Tech student who builds AI tools and the backend systems that keep them running. Give me a research paper, a traffic clip, or the last four overs of an IPL chase and I'll probably find a project in it.

[Connect with me on LinkedIn ↗](https://www.linkedin.com/in/rajat-malik-bb228a323/) · [Kaggle](https://www.kaggle.com/rajat45654)

## 🔬 Project spotlight

**[Multi-Agent Research Assistant](https://github.com/Rajat45654/Multi_Agent_Research_Assistant_System)** tackles a question I care about. When a model gives me an answer, can I trace it back to the paper? It runs locally, searches a collection of 500 arXiv papers, and returns an answer with citations.

```mermaid
flowchart LR
    A["Find papers"] --> B["Read passages"]
    B --> C["Draft answer"]
    C --> D["Check citations"]
    D -->|Revise| C
```

Under the hood, I combined keyword and vector search so a question can match both an exact term and a passage that phrases the idea differently. A separate critic checks whether the retrieved text supports the answer.

## 🛠️ More things I've built

- **[DistribuQ](https://github.com/Rajat45654/DistribuQ)** · A distributed task queue. Kill a worker mid-job and watch the queue recover the job on a live dashboard.
- **[Traffic Analysis Dashboard](https://github.com/Rajat45654/STMS)** · Draw a line across a road in a video. The dashboard counts vehicles crossing in each direction and maps where traffic builds up.
- **[IPL Win Probability Calculator](https://github.com/Rajat45654/IPL-Win-Probability-Calculator)** · Need 45 off 24 balls? Give the model the match situation and it estimates the chasing team's chances from historical IPL deliveries.

## 🧰 Skills I've put to work

| Area | Hands-on experience |
| --- | --- |
| Language models & search | Combined FAISS vector search with BM25 keyword retrieval, fine-tuned Mistral with LoRA, and evaluated how well answers matched their sources. |
| Backend & distributed systems | Built FastAPI endpoints, scheduled jobs with Redis, tracked their state in PostgreSQL, and streamed updates over WebSockets. |
| Computer vision & frontend | Used YOLO to detect vehicles, tracked them across video frames, and built a React dashboard for exploring the results. |
| Applied machine learning | Turned ball-by-ball cricket data into features such as required run rate and wickets remaining, then trained a random forest with scikit-learn. |
| Testing & tooling | Tested asynchronous Python services with pytest and HTTPX, and used Docker Compose to run multi-service projects locally. |

## ⚡ Outside the repos

I'm working through advanced data structures in C++ and learning how to tell when an AI agent has enough evidence to answer a question. I'm also up for hackathons and team coding competitions.

**Coding profiles** · [LeetCode](https://leetcode.com/u/rajatcd45654/) · [Codeforces](https://codeforces.com/profile/rajatm45654) · [CodeChef](https://www.codechef.com/users/rajatm45654)
