S Casper, C Ezell, C Siegmann, N Kolt, TL Curtis, B Bucknall, A Haupt,+
Black-box access is insufficient for rigorous ai audits
FAccT 2024 ACM Conference on Fairness, Accountability, and Transparency,

# ABSTRACT

* External audits of AI systems are incre recognized as a key mech for AI govern
  * black-box access, in which auditors can only query the system and observe
* white-box access to the system’s inner workings 
  (eg weights, activations, gradients) 
  allows an auditor to perform stronger attacks, more thoroughly interpret
  models, and conduct fine-tuning.
* outside-the-box
  * training and deployment information (eg methodology, code, documentation,
  data, deployment details, findings from internal evaluations) 
  * allows auditors to scrutinize [examin] the development process and 
    design more targeted evaluations. In this paper, 
* we examine the limitations of black-box audits and the 
  advantages of white~ and outside-the-box audits. 
  * We also discuss technical, physical, and legal safeguards for performing
    these audits with minimal security risks.
* different forms of access can lead to very different levels of evaluation, we
  conclude that 
  * transparency regarding the access and methods used by auditors is necessary
    to properly interpret audit results, and 
  * white~ and outside-the-box access allow for substantially more scrutiny
