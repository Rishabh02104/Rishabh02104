![ Rishavendra Sharma | Full-stack engineering and applied AI ](assets/cover.svg)

<p align="center">
  <a href="https://rishavendra-os-v2.vercel.app/"><strong>Explore my portfolio</strong></a> &nbsp; / &nbsp;
  <a href="https://rishavendra-os-v2.vercel.app/Rishavendra-Sharma.pdf">Resume</a> &nbsp; / &nbsp;
  <a href="https://www.linkedin.com/in/rishavendra-sharma-94b8ba286/">LinkedIn</a> &nbsp; / &nbsp;
  <a href="https://www.kaggle.com/rishavendrasharma">Kaggle</a> &nbsp; / &nbsp;
  <a href="mailto:rishavendrasharma9353@gmail.com">Email</a>
</p>

# Hi, I'm Rishavendra Sharma

I build web applications and machine learning tools in Gujarat, India. Lately I've been spending a lot of time on two questions: **Can I explain where this number came from? And can someone else reproduce it?**

One of my resume reports once showed **92**. The four scores underneath it averaged **90.5**. It was a small discrepancy, but it changed how I built CareerForge. I moved the arithmetic into tested code and gave the language model a different job: explaining what could be improved.

That distinction comes up in my other work, too. A road mask needs a scale before it can tell you a distance. A job application needs confirmation before you can count it as sent. Here are the projects where I've worked through those problems.

**Open to software engineering, frontend and applied AI opportunities in India.** B.Tech in Computer Science and Design, Indrashil University, 2022–2026.

## 01 · CareerForge.AI

[Try the app](https://careerforge-ai-red.vercel.app/) · [Explore the repository](https://github.com/Rishabh02104/Careerforge-ai) · [Read the scoring tests](https://github.com/Rishabh02104/Careerforge-ai/blob/main/tests/resume.test.mts)

I wanted resume feedback to lead somewhere useful. A candidate can review a document, see which areas need supporting evidence, and move into interview practice or a learning roadmap.

I test the rubric with small changes to the same resume. Repeating an accomplishment should not give it extra weight. Adding a different, measurable result should. That makes it easier to spot a scoring regression than comparing two unrelated resumes.

**Built with** Next.js, TypeScript, React and Groq.

## 02 · Roadmap | Drone imagery to road measurements

[Run the model](https://roadmap-road-measurement.streamlit.app/) · [Explore the repository](https://github.com/Rishabh02104/drone-binary-terrain-mapping)

I started with a broader terrain reconstruction idea. The available imagery couldn't support reliable 3D reconstruction, so I narrowed the question: **how much of this image is road, and how wide is it along a bend?**

```mermaid
flowchart LR
  A[Drone image] --> B[U-Net or patch CNN]
  B --> C[Road mask]
  C --> D[Centerline]
  C --> E[Distance to edge]
  D --> F[Width samples]
  E --> F
  F --> G[Measurements]
  H[Scale and camera assumptions] --> G
```

The most useful output is the overlay. It lets you see whether the predicted road follows the actual road before trusting the reported length or width. The app also includes manual labeling, land cover classification and GeoJSON export.

**Built with** Python, PyTorch, OpenCV, SciPy and Streamlit.

## 03 · AI Job Agent

[Explore the repository](https://github.com/Rishabh02104/AI_Job_Agent) · [Inspect the matching logic](https://github.com/Rishabh02104/AI_Job_Agent/blob/main/backend/agents/scorer.py)

I built this around my own job search. Matching keywords was easy; deciding whether a listing actually made sense for me was harder. A senior position can mention every tool on my resume and still be a poor match.

The agent collects listings, compares embeddings, drafts application materials and tracks progress. My current focus is separating what a browser *attempted* from what an employer *confirmed*. Form automation is experimental, particularly on sites with custom questions or sign-in requirements.

**Built with** FastAPI, MiniLM, PostgreSQL, pgvector, Playwright and Next.js.

## 04 · RishavendraOS

[Explore V2](https://rishavendra-os-v2.vercel.app/) · [V2 source](https://github.com/Rishabh02104/RishavendraOS-V2) · [Visit V1](https://rishavendra-os.vercel.app/) · [V1 source](https://github.com/Rishabh02104/RishavendraOS)

I kept both versions online because they answer different design questions. V1 explores a dark, immersive workspace. V2 puts an interactive blue point cloud on a light grid and gives readers a choice: explore the brain, browse the work index, or open Recruiter Mode for a quick summary.

My favorite implementation detail is how the renderer connects neighboring points. A spatial grid helps the lines follow nearby folds without drawing long chords through the brain.

**Built with** Three.js, GLSL, Next.js, TypeScript and Framer Motion.

## Kaggle | My learning notebook

[My Kaggle profile](https://www.kaggle.com/rishavendrasharma) · [Open all eight studies](https://rishavendra-os-v2.vercel.app/#kaggle-hub)

I use competitions to practice evaluation, debugging and experimental design. These are independent learning notes. Some cover experiments I ran, others cover code I reviewed or approaches I scoped.

### Two investigations I keep coming back to

**Name That LLM · Attribution across 18 models**

I found two ways validation could see information it shouldn't. TF-IDF had been fitted on the full dataset, and validation features used prompt IDs that would need to be inferred at submission time. I grouped folds by prompt, moved preprocessing inside each fold and inferred groups for validation. Because I used those folds to choose blends, I treat the results as development evidence.

**Gemma 4 Developer Agent · Debugging a four-GPU run**

Evaluation failed before the first optimizer step. I traced it to indexing tensors across devices and replaced the tensor index with an integer suffix length. A small CPU comparison let me inspect loss and gradients with masked tokens. That checks the change in isolation; a complete multi-GPU training run still needs verification.

### Six more studies

| Study | Question I explored | What I took away |
| --- | --- | --- |
| RSNA Knee | Which prediction source changes a blend? | Freeze the input predictions before comparing weights. |
| Enveda CASMI26 | Why did a molecular candidate drop in rank? | Check candidate coverage before tuning the ranker. |
| Google Quantum AI | Does a circuit refinement still satisfy the task constraints? | Run each candidate through the same reference evaluator. |
| AI Agent Security | What gets lost when evaluating only the final action? | Replay the full sequence of tool interactions. |
| Kaggriculture | What can I realistically test within an 18-hour window? | Define a runnable baseline and one submission entry point first. |
| Biohub Cell Tracking | Where do tracking errors start? | Separate detection errors within a frame from linking errors between frames. |

## Tools I reach for

| Work | Tools |
| --- | --- |
| Interfaces and motion | TypeScript, React, Next.js, Tailwind CSS, Framer Motion |
| Graphics | Three.js, React Three Fiber, GLSL |
| APIs and data | Python, FastAPI, Node.js, PostgreSQL, Supabase, pgvector |
| ML and vision | PyTorch, OpenCV, NumPy, SciPy, scikit-image, sentence-transformers |
| Testing and delivery | Playwright, pytest, Node test runner, GitHub Actions, Vercel, Streamlit |

## Code across four repositories

![CareerForge is mostly TypeScript, Roadmap is mostly Python, AI Job Agent combines Python and TypeScript, and V2 mixes TypeScript and CSS.](assets/languages.svg)

Each bar represents one repository. The number on the right is its total language bytes in decimal kilobytes. This is a snapshot of GitHub's language breakdown, not a proficiency score. Other includes HTML and JavaScript.

## Contribution history

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Rishabh02104/Rishabh02104/output/github-snake-dark.svg">
  <img width="100%" src="https://raw.githubusercontent.com/Rishabh02104/Rishabh02104/output/github-snake.svg" alt="Animated GitHub contribution calendar for Rishabh02104">
</picture>

[How this animation is generated](.github/workflows/snake.yml) · [Browse my repositories](https://github.com/Rishabh02104?tab=repositories)

## Get in touch

Working on a product that needs a thoughtful interface, a computer vision pipeline or a better way to evaluate a model? I'd love to hear about the problem you're trying to solve.

**[rishavendrasharma9353@gmail.com](mailto:rishavendrasharma9353@gmail.com)** · [LinkedIn](https://www.linkedin.com/in/rishavendra-sharma-94b8ba286/)
