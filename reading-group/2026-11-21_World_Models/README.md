# World Models: How AI Agents Learn the Rules of Their Environment

**FinHorizons Reading Group 01**

- **Presenters:** [Qingren Yao](https://qingrenn.github.io/), Eindhoven University of Technology, and [Yudi Zhang](https://reedzyd.github.io/), Delft University of Technology
- **Date:** Saturday 21 November 2026, 13:00 GMT (14:00 CET), online on Zoom
- **Recording:** [YouTube](https://www.youtube.com/watch?v=7QgjLU_LJLw)
- **Slides:**
  - Qingren Yao: [PDF](./Qingren_Yao_World_Models_A_Tutorial_from_an_Agent_Centric_Perspective.pdf) (*World Models: A Tutorial from an Agent-Centric Perspective*)
  - Yudi Zhang: [PDF](./Yudi_Zhang_Dream_to_Control_Learning_Behaviors_by_Latent_Imagination.pdf) (*Dream to Control: Learning behaviors by latent imagination*)

## About the session

A world model is an agent's internal picture of how its environment works: given what it sees now and the action it takes, the model predicts what happens next, so the agent can test a plan before acting on it. Agents built on large language models increasingly learn such models from their own experience, by acting, recording what happened and revising the model whenever its predictions turn out wrong.

In this first session of the FinHorizons Reading Group, Qingren Yao and Yudi Zhang walk through recent papers on how agents learn world models through interaction, and on the forms a world model can take: executable code, structured text and graphs, plain natural language, or the latent states used by Dreamer-style models. The discussion then turns to what these methods can and cannot do yet, and what they could mean for finance, where the environment is a market whose rules keep shifting.

## Papers

| Presenter | Paper | Authors, venue, year |
|---|---|---|
| Qingren Yao | [Recurrent World Models Facilitate Policy Evolution](https://arxiv.org/abs/1809.01999) | David Ha, Jürgen Schmidhuber · NeurIPS 2018 |
| Yudi Zhang | [Dream to Control: Learning Behaviors by Latent Imagination](https://arxiv.org/abs/1912.01603) | Danijar Hafner, Timothy Lillicrap, Jimmy Ba, Mohammad Norouzi · ICLR 2020 |
| Further reading | [Towards Financial World Modeling](https://arxiv.org/abs/2610.09048) | Humzah Merchant, Alec Guthrie, Simon Mahns, Randall Balestriero, Bradford Levy · NeurIPS 2026 |

## About the presenters

[Qingren Yao](https://qingrenn.github.io/) is a PhD candidate at Eindhoven University of Technology, supervised by Joaquin Vanschoren, with an MS from Tianjin University and research experience at HKUST (Guangzhou) and Shanghai AI Laboratory. Qingren works on agent systems, multimodal intelligence and foundation models, and coordinates FinHorizons events.

[Yudi Zhang](https://reedzyd.github.io/) is a postdoctoral researcher at Delft University of Technology and a visiting researcher at the Max Planck Institute for Intelligent Systems, after a PhD at Eindhoven University of Technology. Yudi's research is on learning agents: agents that improve from experience and feedback, including self-evolving agents built on large language models and agents that use symbolic rule knowledge.

## Recording chapters

The recording opens with a short introduction to world models, read by the FinHorizons fox (AI-generated voice), followed by the two talks.

| Time | Section |
|---|---|
| 0:00 | Welcome |
| 0:29 | Our presenters |
| 1:12 | What is a world model? |
| 2:25 | How does an agent get one? |
| 3:01 | Why finance cares |
| 3:40 | Today's two papers |
| 4:18 | Talk 1 · Qingren Yao: World Models, a tutorial from an agent-centric perspective |
| 5:25 | Agent: one who acts |
| 7:10 | Environments: from games to the real world |
| 8:03 | The real world is complicated |
| 10:30 | World models: predicting how the world responds |
| 11:45 | Recurrent World Models: predict in the model, then act for real |
| 15:19 | Training V-M-C: only C sees the reward |
| 17:13 | Does the world model help? |
| 18:19 | Train agents in the dream, then play for real |
| 20:18 | Cheating the dream: perfect in M, broken in reality |
| 22:27 | VAGEN: VLM agents that model the world |
| 24:52 | DreamGym: an LLM experience model as the environment |
| 27:39 | More sources |
| 27:59 | Talk 2 · Yudi Zhang: Dream to Control (Dreamer) |
| 28:25 | How RL is usually trained |
| 30:02 | A world model is a learned stand-in for the environment |
| 32:33 | A world model helps policy learning in multiple ways |
| 34:01 | Dreamer: learning behaviors by latent imagination |
| 36:52 | Dreamer repeats three steps |
| 38:20 | The world model lives in a latent space |
| 39:30 | 20 visual control tasks, one set of hyperparameters |
| 40:11 | What came next: DreamerV2 and DreamerV3 |
| 42:19 | With LLMs, the world model can take many more forms |
| 44:45 | What it could mean for finance |

---

FinHorizons Foundation is an open research community advancing responsible AI in finance. Upcoming events and registration: [finhorizons.org](https://finhorizons.org)
