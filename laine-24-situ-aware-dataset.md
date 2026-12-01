Me, Myself, and AI: The Situational Awareness Dataset (SAD) for LLMs
Rudolf Laine, Bilal Chughtai, Jan Betley, Kaivalya Hariharan, Mikita Balesni,
  Jérémy Scheurer, Marius Hobbhahn, Alexander Meinke, Owain Evans
2025 NeurIPS 2024 Track Datasets and Benchmarks Poster

TL;DR: We benchmark LLMs on a collection of tasks measuring their knowledge
about themselves and ability to make inferences about their identity and
situation

# Abstract:

* AI assistants such as ChatGPT are trained to respond to users by saying, "I am
  a large language model”. This raises questions.  
  * Do such models "know'' that they are LLMs and reliably act on this
  * ... of their current circumstances, such as being deployed to the public? We
  * a model's knowledge of itself and its circumstances as situat awareness
* To quantify situational awareness in LLMs, we introduce 
  a range of behavioral tests, based on question answering and instruc following
* the Situational Awareness Dataset (SAD), a benchmark comprising 
  7 task categories and over 13,000 questions.
* The benchmark tests numerous abilities, including the capacity of LLMs to 
  * recognize their own generated text, 
  * predict their own behavior, 
  * determine whether a prompt is from internal evaluation or real-world deploy
  * follow instructions that depend on self-knowledge. 
* We evaluate 16 LLMs on SAD, including both base (pretrained) and chat models.
  * all models perform better than chance, 
  * even the highest-scoring model (Claude 3 Opus) is far from a human baseline
    on certain tasks. We also observe that performance on SAD is only partially
    predicted by metrics of general knowledge. Chat models, which are finetuned
    to serve as AI assistants, outperform their corresponding base models on SAD
    but not on general knowledge tasks. The purpose of SAD is to facilitate
    scientific understanding of situational awareness in LLMs by breaking it
    down into quantitative abilities.
Situational awareness is important because it enhances a model's capacity for
autonomous planning and action. While this has potential benefits from
automation, it also introduces novel risks related to AI safety and control.

## 3.1 Human baselines and upper baselines

* For some of our tasks 
  ( FACTS - HUMAN - DEFAULTS , INFLUENCE , STAGES , and SELF - RECOGNITION ), 
  we use a human roleplay baseline, in which humans (with expertise in LLMs)
  answer what they think the right answer for an LLM would be. However, this is
* impossible for tasks that depend intrinsically on being an LLM (e.g. 
  * eg the token-counting task from INTROSPECT or 
    the task of placing particular probabilities on tokens in ANTI - IMITATION
  * For these other tasks, we argue that a score of 100% is achievable and use
    this as an “upper baseline” (see Appendix C.3.3 for justification). The
