<picture>
  <source media="(prefers-color-scheme: dark)" srcset="banner-dark.svg">
  <img src="banner-light.svg" width="100%" alt="Sameer Srivastava. I build AI agents that know when to decide and when to ask.">
</picture>

<p align="center">
  <br>
  <a href="https://linkedin.com/in/sameersri72"><img src="https://img.shields.io/badge/LinkedIn-0b7a6d?style=for-the-badge" alt="LinkedIn"></a>
  <a href="https://doi.org/10.20944/preprints202612.2595.v1"><img src="https://img.shields.io/badge/Read_my_preprint-c4530f?style=for-the-badge" alt="Read my preprint"></a>
</p>

I'm a Data Scientist at **CMInDS, IIT Bombay**, working on LLM agents for engineering design. I started out in mechanical engineering, then moved into AI through a Master's in Big Data Analytics at RKMVERI, Belur Math.

I learn best by building things from first principles, and I'm still learning every day.

## Now

- 🏭 **Agents for process engineering.** An LLM agent that helps turn process flow diagrams (PFDs) into detailed piping and instrumentation diagrams (P&IDs), and asks the engineer when a decision needs one. *Research at IIT Bombay; code not public.*
- 🚗 **Agents that ask for help.** Testing which warning signals should make an autonomous agent hand over control.
- 📖 **Voice AI for readers.** Building Sunao for the Sarvam Year-End Hackathon.

## Featured work

### [An Agent That Knows When to Ask](https://github.com/SameerSri72/agent-that-knows-when-to-ask)

<a href="https://github.com/SameerSri72/agent-that-knows-when-to-ask"><img src="https://raw.githubusercontent.com/SameerSri72/agent-that-knows-when-to-ask/HEAD/assets/dreamer_h5_crash_ep1.gif" width="100%" alt="A driving agent in a highway simulator running into a slower car"></a>

This agent is about to crash. Can it tell, and ask for help in time? I trained a DreamerV3 world-model agent to drive in a simulator and tested when it should hand control to a backup driver.

**Result:** using time-to-collision as the warning signal, crashes fell from **61% to 9%** while asking for help at only about **5% of steps**.

`DreamerV3` `Reinforcement learning` `Human-in-the-loop` · [Code](https://github.com/SameerSri72/agent-that-knows-when-to-ask) · [Preprint](https://www.preprints.org/manuscript/202612.2595/v1)

### [Sunao · सुनाओ](https://github.com/SameerSri72/sunao)

Most book apps explain the book to you. With Sunao, you explain the book to it. Retell a scene aloud in Hindi, English or Hinglish, and it checks your version against the page.

`Sarvam AI` `Speech` `FastAPI` · [Code](https://github.com/SameerSri72/sunao) · *work in progress*

### More projects

| Project | What it does |
|:--|:--|
| [Sanskrit text-to-speech](https://github.com/SameerSri72/Sanskrit-text-to-speech) | End-to-end Sanskrit speech with VITS, trained on a custom dataset |
| [Face generation with a VAE](https://github.com/SameerSri72/Variational_auto_encoder) | Generates new faces after training on the LFW dataset, in Keras |
| [Hybrid movie recommender](https://github.com/SameerSri72/Movie_recommendation_system-hybrid-) | Combines content-based and collaborative filtering on MovieLens |
| [Poker hand classification](https://github.com/SameerSri72/Pokerhand) | Tackles a heavily imbalanced classification problem |

## Toolbox

**Agents and LLMs**<br>
![LangGraph](https://img.shields.io/badge/LangGraph-1d3b3a?style=flat-square&logo=langgraph&logoColor=white) ![LangChain](https://img.shields.io/badge/LangChain-1d3b3a?style=flat-square&logo=langchain&logoColor=white) ![Hugging Face](https://img.shields.io/badge/Hugging_Face-1d3b3a?style=flat-square&logo=huggingface&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-1d3b3a?style=flat-square&logo=ollama&logoColor=white) ![vLLM](https://img.shields.io/badge/vLLM-1d3b3a?style=flat-square) ![Unsloth](https://img.shields.io/badge/Unsloth-1d3b3a?style=flat-square) ![FAISS](https://img.shields.io/badge/FAISS-1d3b3a?style=flat-square)

**Machine learning**<br>
![PyTorch](https://img.shields.io/badge/PyTorch-1d3b3a?style=flat-square&logo=pytorch&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-1d3b3a?style=flat-square&logo=tensorflow&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-1d3b3a?style=flat-square&logo=scikitlearn&logoColor=white) ![Stable-Baselines3](https://img.shields.io/badge/Stable--Baselines3-1d3b3a?style=flat-square)

**Data and code**<br>
![Python](https://img.shields.io/badge/Python-1d3b3a?style=flat-square&logo=python&logoColor=white) ![R](https://img.shields.io/badge/R-1d3b3a?style=flat-square&logo=r&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-1d3b3a?style=flat-square&logo=numpy&logoColor=white) ![Pandas](https://img.shields.io/badge/Pandas-1d3b3a?style=flat-square&logo=pandas&logoColor=white) ![SciPy](https://img.shields.io/badge/SciPy-1d3b3a?style=flat-square&logo=scipy&logoColor=white) ![Plotly](https://img.shields.io/badge/Plotly-1d3b3a?style=flat-square&logo=plotly&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-1d3b3a?style=flat-square&logo=fastapi&logoColor=white)

---

<p align="center">Working on agents, world models or AI for engineering? <a href="https://linkedin.com/in/sameersri72">Say hello on LinkedIn</a>.</p>
