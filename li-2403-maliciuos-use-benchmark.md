The WMDP Benchmark: Measuring and Reducing Malicious Use With Unlearning
N Li, A Pan, A Gopal, S Yue, D Berrios, A Gatti, J D. Li, A Dombrowski, et al
arXiv:2403.03218 [cs.LG]

https://www.wmdp.ai/

* The White House AI Action Plan 
  highlights the risks of LLMs empowering malicious actors in developing
  biological, cyber, and chemical weapons. To measure these risks, 
* eval: government institutions and major AI labs are developing evaluations for
  * hE private, preventing further research into mitigating risk.
  * focus on only a few, highly specific pathways for malicious use. To fill
* we publicly release the Weapons of Mass Destruction Proxy (WMDP) benchmark, a
  * 3,668 multiple-choice questions that serve as a proxy measurement of
    hazardous knowledge in biosecurity, cybersecurity, and chemical security.
  * developed by a consortium of academics and technical consultants, and was
  * filtered to eliminate sensitive information prior to public release. WMDP
* two roles: first, as an 
  * evaluation for hazardous knowledge in LLMs, and second, as a benchmark for
  * unlearning methods to remove such hazardous knowledge. To guide progress on
* we develop RMU, a SOTA unlearning method based on controlling model
  representations.
  * reduces model performance on WMDP while 
    maintaining general capabilities in areas such as biology and CS, suggesting
