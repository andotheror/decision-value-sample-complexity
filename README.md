# How Many Samples Determine the Value of Every Decision Problem?

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/decision-value-sample-complexity.html) | [DOI](https://doi.org/10.5281/zenodo.25765501)

How many labeled observations determine the best attainable reward from a representation before a downstream decision task is chosen?

The model is a statistical experiment with d states and k possible outputs. For one specified prior and a reward menu with at most M actions, let r be the smaller of d and the ceiling of log M. At fixed small accuracy the worst-case sample requirement per state has order k min{1, r/log(ek)}. Adaptive sampling requires a total budget of order r times this quantity. The paper also characterizes simultaneous estimation over all bounded decision tasks and explains why ordinary classification retains logarithmic savings even with many classes.

Keywords: statistical experiments, Blackwell comparison, minimax estimation, discrete distribution estimation, Bayes value
