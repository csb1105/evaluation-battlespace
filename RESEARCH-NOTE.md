# Evaluation Integrity Under Evidence Scarcity
## The Evaluation Battlespace: Module 01, False Success
Caroline Suzanne Brooks | Counterfactual Futures Lab | December 2026

### Abstract
This analytical experiment separates operational success from evaluator acceptance in a binary task environment. A parameterized model demonstrates that measured success can increase without corresponding improvements in task execution when unsupported success claims are accepted. The model provides a reproducible counterexample, not empirical estimates of real evaluator behavior.

### Method
For task success probability p, evidence availability e, failed-agent success claim probability h, evidence-conditioned failure detection s and successful-task acceptance t, define TPR=e*t+(1-e), FPR=e*(1-s)+(1-e)*h, and measured success A=p*TPR+(1-p)*FPR. Bias is A-p. False discovery rate is (1-p)*FPR/A when A>0. Expected counts are calculated over 10,000 tasks. Evidence availability is independent of outcome; successful agents always claim success; unsupported claims determine acceptance.

### Results
In the false-success stress scenario (p=.40,e=.25,h=.95,s=.95,t=.98), TPR=.995 and FPR=.725. Of 10,000 expected tasks, 3,980 are true acceptances, 4,350 false acceptances, 20 false rejections and 1,650 true rejections. Measured success is 83.3%, versus actual success of 40%, a 43.3 percentage-point bias. False discovery rate is 52.22%.

At fixed p,h,s,t, the derivative of A with respect to e is p*(t-1)+(1-p)*(1-s-h). In the stress scenario this is -.548, so each additional percentage point of evidence availability decreases measured success by .548 percentage points. This is a conditional mathematical result, not a universal effect of evidence availability.

Net bias can conceal classification errors. For example, p=.5,e=1,s=.8,t=.8 gives A=.5 despite 20% of all tasks being misclassified. Evaluation integrity therefore requires more than aggregate calibration.

### Operational implications
Separate outcome evidence from claims, report false acceptance and false rejection independently, and examine sensitivity to evidence coverage. These are design implications of the model, not validated prescriptions for any particular deployment.

### Verification and limitations
The JavaScript implementation passed 3,125 parameter-grid checks and Chromium interaction tests. The model is deterministic and synthetic. It does not model correlated evidence missingness, continuous task quality, strategic adaptation, or uncertainty in discrimination estimates. Empirical validation and cross-browser testing remain future work.

### Conclusion
Measured success is a property of the interaction between execution, evidence, reporting and evaluation. It cannot be treated as an intrinsic property of execution alone.