Position: Interpretability Can Be Actionable
Hadas Orgad, Fazl Barez, Tal Haklay, Isabelle Lee, Marius Mosbach, Anja Reusch,
  Naomi Saphra, Byron C Wallace, Sarah Wiegreffe, Eric Wong, Ian Tenney, M Geva
Published: 30 Apr 2026, Last Modified: 25 Jun 2026ICML 2026 Position Paper

# TL;DR
* interpretability research lacks clear success criteria, and
* we propose new core evaluation standard
  * actionability: alongside
    * = insights enable real-world decisions and interventions
  * explanatory depth

# Abstract

* Interpretability aims to explain the behavior of deep neural networks
  * much of this work has not translated into practical impact, raising
  * we: interpretability can be actionable
* The central missing ingredient is not new methods, but evaluation criteria:
  * actionability
    * the extent to which insights enable concrete decisions and interventions
      beyond interpretability research itself. We define actionable
    * two dimensions—concreteness and validation—and
* we analyze the barriers currently preventing real-world impact. To address
  + five domains where interpretability offers unique leverage
  * ie a framework for actionable interpretability with evaluation criteria
    aligned with practical outcomes. Our goal is not to downplay exploratory

# 1 Intro

* Interpretability research seeks to explain modern machine learning systems,
  often by studying
  model representations, specific behaviors or capabilities, or internal mechs
  * a large and active research area (Mosbach+ 2024; Maslej+ 2025), driven by
  * intuition: understanding models should help make them
    more reliable, efficient, safer, and aligned with human values
    (Bereska & Gavves, 2024)
* lacking practical impact such as informing changes to
  models, training practices, deployment decisions, or policy
  (Krishnan, 2020; Greenblatt+ 2023; Potts, 2025), motivating
  * calls to focus on clearly demonstrable outcomes beyond “understanding”
    (Haklay+ 2025b; Upadhyay & Barez, 2025; Nanda+ 2025; Barez, 2026)
  * we draw in part on discussions from the ICML 2025 workshop on actionable
    * workshop aimed to foster dialogue on leveraging interpretability insights
* we argue that interpretability research should be evaluated not only by/but
  * how well it explains models, but by
  * what those explanations enable us to do. That is, interpretability should
    * actionability. The title’s “can” is therefore intentional: it pushes back
    * interpretability not only offers understanding, and reflects our claim
    * can become actionable if it is built and evaluated toward actionable
* explicitly track not only what we understand, but
  what that understanding enables us to do
  * != all interpretability work must immediately yield actionable outcomes,
  * != purely exploratory contributions lack value
  * methodological novelty and demonstrated applications are not at odds —
    * grounding findings in real-world actions holds methods to a higher
    * insights reflect genuine model behavior rather than artifacts of a anal
  * What is missing is not methods, but evaluation criteria:
  * a _shared framework_ for determining when interpretability research is
    successful from a practical, decisionoriented perspective. We therefore
* we analyzing current limitations, identifying opportunities for impact, and
  suggesting practical tools to increase actionability
* Figure 1 translates our central thesis into concrete steps for researchers
  1. Define a clear goal. Identify a specific problem that your
     interpretability question aims to solve
  2. Identify your audience. Communicate insights according to stakeholders:
     * developers, practitioners, policymakers
  3. Propose concrete actions
    * What decisions or interventions your insights enable
  4. Validate empirically
    * Implement the proposed action and demonstrate its effects
  5. Evaluate in realistic settings
    * large-scale models and non-synthetic datasets
  6. Actionability as success criteria
    * as described in Section 6
    * Surpasses standard baselines (prompting, fine-tuning)
    * Generalizes across setting variations and seeds
    * Produces targeted effects without degrading other capabilities
    * Yields useful explanations for target audience
      * if not, whether they can be translated into a more accessible form
* Scope. We consider interpretability in modern machine learning,
  * focusing on deep learning and foundation models
  * we draw many examples from LLMs, nL our arguments apply broadly to any DNN
  * a position paper: rather than an exhaustive survey, we propose
* interpretability vs XAI
  * interpretability: work that analyzes models to understand their behavior,
    representations, mechanisms, or internal computations. This
  * overlaps with explainable AI (XAI), but the emphasis differs
  * XAI often treats explanations as human-facing communication objects,
    evaluated by how well they help users understand or act on model outputs
  * interpretability work in ML studies
    models as objects of scientific inquiry, often without specifying a user or
    downstream decision. Our argument is directed mainly at this latter
The paper is organized as follows:

# 2 Actionable interpretability

# 3 Barriers that prevent interpretability from achieving real-world impact
---
The rest of the paper paves the way towards more actionable interpretability

# 4 Opportunities for actionability

# 5 A framework for categorizing actions

# 6 Evaluation criteria aligned with actionability

# 7 Counter-arguments

## Is actionability the right goal? 

* Some defend interpretability as basic science regardless of actionability.
  * Bau (2025) argues for curiosity-driven research 
    since we do not yet know which techniques may permit actionable insights.
  * We do not disagree. 
    A narrow interpretation of actionability as a strict requirement 
    could shift incentives toward short-term, application-oriented work 
    at the expense of basic research, which is not our intent. 
  * Basic and actionable interpretability should be viewed as complementary
    * basic research creates the foundation that enables actionability later,
  * not that all work must be actionable, but that 
    nL all work should reflect on where it sits relative to actionability: 
    * what downstream problem it may eventually contribute to, and 
    * what future steps might connect its findings to concrete outcomes, 
      even if speculative. This is a low bar that does 

## How should actionability be defined and measured? 

* Many believe interpretability’s value lies in AI safety 
  (Nanda 2022; Olah 2023; Anwar+ 2024; Amodei 2025; Marks+ 2025; Shah+ 2025).
  * safety is the singular actionable goal (Greenblatt+ 2023; Nanda, 2022;
    Nanda+ 2025; Hendrycks & Hiscott, 2025; Marks, 2025), and 
    performance improvements represent “dual use” problem 
    (Segerie, 2023; So8res, 2023; Shovelain & Mckernon, 2023). 
    * Segerie, C.-R.  
      Against almost every theory of impact of interpretability, 2023.
      LessWrong Blogpost lesswrong.com/posts/LNA8mubrByG7SFacm/against-almost
    * So8res.
      If interpretability research goes well, it may get dangerous, April 2023.
      lesswrong.com/posts/BinkknLBYxskMXuME/if-interpretability-research-goes
    * Shovelain, J. and Mckernon, E.
      The risk-reward tradeoff of interpretability research, July 2023.
      lesswrong.com/posts/HdqdqNC3MyABHzSqf/the-risk-reward-tradeoff-of-interpre
* We argue for a broader framework centered on human users, 
  encompassing both safety and performance improvements.

## Is actionability achievable? For practitioners whose 

* If priority is building better models, there must be decisive evidence that
  * ? interpretability methods outperform alternatives with minimal additional
    effort. We 
  * currently lack this evidence for many research lines, contributing to
    distrust within the broader ML community. However, we can reduce skepticism
    by ensuring baselines include non-interpretability methods, as we discuss
* community efforts aim to unify the discussion around actionability 
  (Haklay+ 2025b)
  * Haklay T, Orgad H, Reusch A, Mosbach M, Wiegr- effe S, Tenney I, and Geva M. 
    1st Actionable Inter- pretability Workshop at ICML, July 2025b. URL https:
  * the community is actively pivoting [turn or balance on a central point]
    (Gao, 2025; Ho, 2025; Steinhardt & Schwettmann, 2024; Marks, 2025). We have
* interpretability is already actionable in many scenarios (Section 5).

# 8 Related work 8

## Conceptual and position work. 

* Lipton (2018): interpretability is an overloaded term, and distinguishes
    * transparency (understanding how a model works) and 
    * post-hoc interpretability (explaining its decisions after the fact). 
  * Miller (2019): interpretability requires attention to user and social context
    * much work neglects decades of findings from philosophy, psycho, & cog sci
      * research highlights how explanations should be grounded. Similarly,
  * Jacovi & Goldberg (2021): the role of social attribution in explanations
    * implicit attribution of intent to models. 
  * Rudin (2019): researchers should
    * abandon post-hoc explanations of models entirely and
    * focus on inherently interpretable models.
* Others (Doshi-Velez & Kim, 2017) argue that 
  without clear criteria, interpretability research may 
  prioritize intuitively appealing methods over practically valuable ones. 
  * While their emphasis aligns with actionable interpretability, 
  * hE we contend evaluation should focus on the specific interventions and
    decisions the insights enable. 
* Calderon & Reichart (2025) note that 
  NLP interpretability often fail to generalize beyond their initial domains
  * importance of defining stakeholders. While complementing to our view, our
* Nanda+ (2025) advocate a “pragmatic” approach to interpretability that
  focuses on solving specific problems 
  rather than solely reverse-engineering models, using 
  * meaningful “proxy tasks” to drive rapid iteration. On the other hand, 
* Bau (2025) argues for the importance of curiosity-driven research, noting
  * we cannot yet predict which interpretability techniques 
    may yield actionable insights in the future.
* XAI literature has developed extensive 
  taxonomies of explanation goals, techniques, and application domains
  (Došilović+ 2018; Mersha+ 2024)
  * hE XAI often treats explanations as 
    communication objects intended for human users, 
    whereas much recent interpretability work in ML venues studies 
    models as objects of scientific inquiry, focusing on 
    internal computations, representations, mechanisms, and features. 
  * we are directed primarily at this latter community, 
    where audience, downstream use, and practical decision-making are 
    not yet standard evaluation criteria.

## Actionable Explainability. 

* originates primarily from human-AI interaction (HCI) and 
  algorithmic recourse research, 
* enabling individuals to act on model outputs. An 
* explanation is considered “actionable” if it 
  * helps a person understand the changes needed to receive a different outcome
    (Joshi+ 2019; Ustun+ 2019; Karimi+ 2021; Singh+ 2024). For
    * eg increasing income to obtain a loan approval.
  * Other approaches (Singh+ 2023; Poyiadzi+ 2020) define actionability as 
    the ability to translate explanations into feasible behavioral changes,
  * the idea was also extended to human-in-the-loop settings (Saranti+ 2022),
    allowing domain experts to directly adjust model parameters.
* Actionability is also central to explanatory debugging and interactive ML
  * explanations can 
    help users diagnose and correct model behavior through iterative feedback
    (Kulesza+ 2015) and 
    support interactive learning systems more broadly (Teso+ 2023).
* These works anticipate our argument 
  that explanations are most valuable when they enable concrete interventions,
  * hE they typically assume tight human-model feedback loops, whereas 
  * hE many modern deep learning systems are large, opaque, and 
    difficult to update or inspect. We target this harder regime. While
* actionable explainability centers on enabling human action, 
  * actionable interpretability reframes interpretability as a way to also
    drive concrete improvements in model performance and reliability, not only
    human understanding.

# 9 An actionable checklist for researchers, summarized in Figure 1. p9
