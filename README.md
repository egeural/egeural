# Hi, I'm Ege Ural 👋

I'm a Computer Engineering student at **Bilkent University** in Ankara, Türkiye. I build full-stack applications, from React interfaces to the database transactions and background jobs behind them. I ranked **151st nationwide** in the quantitative track of Türkiye’s university entrance exam (YKS).

[Website](https://egeural.com/) · [LinkedIn](https://www.linkedin.com/in/ege-ural-ab84152b7/) · [Email](mailto:ege.ural@ug.bilkent.edu.tr)

## Selected projects

### [Bus, rail and flight booking](https://github.com/ErenKerimoglu/CS-353_Project)

What happens when 20 people try to book the last four seats? I wrote a concurrency test for our five-person team's booking system that sends all 20 requests together and checks for four distinct bookings and 16 conflicts.

I also built the loyalty program in **React, Flask and PostgreSQL**. To keep two simultaneous bookings from spending the same points, I locked the customer's membership rows inside the booking transaction.

### [AISC · Local AI coding workspace](https://github.com/egeural/AISC)

I built a workspace where local AI agents can edit project files and pass work to one another. A separate compiler checks generated React components. Reviewers can inspect a patch, request changes or approve it without writing directly to their working directory.

### [Does orientation matter when classifying galaxies?](https://github.com/ErenKerimoglu/CS464_Project)

If you rotate a photo of a galaxy, its shape stays the same. Does a classifier give it the same label?

Our five-person team studied that question using **17,736 images** from Galaxy10 DECaLS. I led training infrastructure and evaluation. I built a [PyTorch trainer](https://github.com/ErenKerimoglu/CS464_Project/blob/main/galaxy/training/trainer.py) that can resume interrupted runs, set up Kaggle and Colab notebooks, and wrote [statistical tests](https://github.com/ErenKerimoglu/CS464_Project/blob/main/galaxy/analysis/stats_tests.py) for comparing models on the same images.

One result stood out. For ViT-S/16, training with rotations and flips raised mean test macro-F1 from **0.784 to 0.861**. Averaging predictions over eight views at inference brought it to **0.866**. [See the comparison across models](https://github.com/ErenKerimoglu/CS464_Project/blob/main/results/tables/e1_table.md).

## Experience

**Jotform · Frontend Engineering Intern**  
June – August 2026

I worked with a teammate on AI Workflow Studio. Users describe a goal in plain language, and a planner turns it into a graph of agents, routing rules and actions. I built the planning and execution logic, integrated services including Slack and Google Calendar, and built the React and TypeScript interface for inspecting workflow runs.

**BAARNE · Software Engineering Intern**  
July – September 2025

I led frontend development for [baarne.com](https://www.baarne.com/), building most of the production interface in React and TypeScript and connecting it to the backend.

## More projects

| Project | What I built |
| --- | --- |
| ClipForge | A video pipeline that transcribes streams, ranks highlights and renders captioned vertical clips for human review. |
| [R2R](https://github.com/CS319-26-SP/Team4) | I built authentication, email verification, password recovery and the user dashboard for our team’s lab paper review platform. |
| [Running Analytics](https://github.com/egeural/MyRunningApp) | A Strava dashboard that lets me compare pace, heart rate and perceived effort across runs. |
| [QuizClasher](https://github.com/egeural/quizclasher) | A multiplayer trivia game with private rooms and live rounds synchronized over WebSockets. |
| [Museum Explorer](https://github.com/egeural/MuseumBlog) | A museum review site with city and country filters, ratings by criterion and a rich-text editor for admins. |
| [Game of Life on FPGA](https://github.com/egeural/VGA-Game-of-Life-Project) | Two SystemVerilog implementations of Conway's Game of Life on a Basys 3 board, with an interactive VGA display. |

## Tools I use

- **Web** — TypeScript, React, Node.js, PHP, FastAPI, Flask
- **Data and ML** — Python, PyTorch, SQL, PostgreSQL
- **Testing and development** — pytest, Playwright, Docker, Git

Away from the keyboard, I run races, play basketball and tennis, and travel.
