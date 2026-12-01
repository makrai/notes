Sleeper Agents: Training Deceptive LLMs that Persist Through Safety Training
E Hubinger, C Denison, J Mu, M Lambert, M Tong, M MacDiarmid, T Lanham, et al
arXiv:2401.05566 [cs.CR]

* Humans are capable of strategically deceptive behavior: behaving 
  helpfully in most situations, but then behaving 
  very differently in order to pursue alternative objectives when given the oppo
* AI sys: could we detect it and remove it using current SOTA safety training?
* we construct proof-of-concept examples of deceptive behavior in LLMs. For
  * eg we train models that write secure code when the prompt states that the
    year is 2023, but insert exploitable code when the stated year is 2024. We
  * such backdoor behavior can be made persistent, so that it is 
    not removed by standard safety training techniques, including 
    supervised fine-tuning, reinforcement learning, and adversarial training
    (eliciting unsafe behavior and then training to remove it). The backdoor
* most persistent in 
  the largest models and in models trained to produce chain-of-thought reasoning
  about deceiving the training process, with the 
  persistence remaining even when the chain-of-thought is distilled away.
* adversarial training can teach models to better recognize their backdoor
  triggers, effectively hiding the unsafe behavior. Our results suggest that,
* ie once a model exhibits deceptive behavior, standard techniques could fail to
  remove such deception and create a false impression of safety.
