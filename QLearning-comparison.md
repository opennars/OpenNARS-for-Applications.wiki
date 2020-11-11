## Running QL comparisons with ONA

Scripts for detailed procedure learning comparisons between branches are available.
The scripts are available in OpenNARS-for-Applications/misc/evaluation/
In this page we will compare QLearnerComparison branch which implements a QLearner-based agent with master.

It demands the following directory structure:
```
BASE/master <- v0.8.5 (built via its build.sh)
BASE/QLearnerComparison <- QLearnerComparison branch (built via its build.sh)
BASE/comparison.py
BASE/plot.py
```
First run BASE/comparison.py to generate the outputs from the procedure learning examples.
Then run BASE/plot.py to generate the output plots from the generated data.

## Weaknesses of QLearning

While there usually exist hyperparameters for examples for which Q-learning will converge to a suitable policy, these hyperparameters either need to be obtained by meta-optimization or hand-tuning by a human, both taking example-specific performance into account. ONA parameters on the other hand are mostly independent of particular examples:
1. ONA does not rely on learning rates and changes thereof. New evidence always weights equally much, and how much it changes an existing belief is only dependent on the amount of evidence which already supports it, making well-reinforced beliefs automatically more stable. 
2. ONA reduces motorbabbling by itself once the hypotheses it bases its decisions on are stable and predict successfully, and hence does not depend on a time-dependent reduction of alpha. 

All time dependencies of hyperparameters are implicitly example-specific, and have hence to be avoided when generality is evaluated. Reduction of learning rate hampers the learner to keep adapting to new circumstances after some time, and temporal reduction of motorbabbling will hamper it from even attemping alternative solutions. Generally, a lower learning rate makes the Q-learner learn slower, making it a potentially bad choice whenever learning speed matters. But also a high learning rate is problematic, it can hamper the Q-learner to refine its behavior further, essentially letting it oscillate between options.

Now where parameter decay has been forbidden, there is still the question what a good tradeoff between learning speed and success ratio after learning is, how high the learning rate should be, which of course depends on the requirements. Most importantly, ONA and generally NARS isn't affected by this tradeoff, due to its way of handling uncertainty and measuring of evidence, especially allowing multiple hypotheses to co-exist to avoid overfitting. These aspects allow it to learn as quickly as the evidence and resources allow for, while not depending on implicit example-specific parameter assumptions.

Example plot from two Pong variants which can be obtained with the scripts mentioned above, displayed for the first 5K steps which show the largest differences in behavior:

![ONA vs. QLearning](https://user-images.githubusercontent.com/8284677/98539357-177c9480-2284-11eb-9ed2-e74df91777fe.png)

![ONA vs. QLearning2](https://user-images.githubusercontent.com/8284677/98542824-6d077000-2289-11eb-9df8-2995d1e68a71.png)

This highlights ONA's quicker learning, allowing it to reach high success rates much earlier. Unfortunately, with the same parameters, the QLearner struggles to find a good state-action mapping in Cartpole in time.

![QL fail](https://user-images.githubusercontent.com/8284677/98542955-a7710d00-2289-11eb-8ca4-f86ac763ee47.png)

In the ONA Alien (a form of space invader) example, both systems learn quickly, here the results are more comparable, though once again ONA finds a good solution earlier, and performs better even within four times the time frame than shown in the plots (see numbers above).

![Alien comparison](https://user-images.githubusercontent.com/8284677/98543077-d5565180-2289-11eb-9559-2b1319e9c2d8.png)

## Distinguished properties of ONA

- Clearly, ONA demands more computational resources, for various reasons. First the correlations it mines are not only about reward as consequent. This allows it to learn temporal patterns even in the absence of reward / goal fulfillment. Second, correlating is not everything its inference is doing, and the general inference mechanisms have their cost.

- There is a similarity in both NARS and RL decision theories, in that actions are chosen which most likely will lead to the desired outcome or reward, though the calculations vary greatly. 

- Another key distinction is that in ONA goals can change, and there can be multiple of them.