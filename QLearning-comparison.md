## Running QL comparisons with ONA

Scripts to compare QLearning with version v0.8.5 (last tested version) are available.
The scripts are available in /home/tc/OpenNARS-for-Applications/misc/evaluation/
It demands the following directory structure:
```
BASE/master <- v0.8.5 (built via its build.sh)
BASE/QLearningComparison <- QLearningComparison branch (built via its build.sh)
BASE/comparison.py
BASE/plot.py
```
First run BASE/comparison.py to generate the outputs from the procedure learning examples.
Then run BASE/plot.py to generate the output plots from the generated data.
Comparison numbers of end performance are also displaced by running evaluation.py in the specific branches.

## Weaknesses of QLearning

While there usually exist parameters for a specific example for which QLearning will converge to a stable policy, these either need to be obtained by meta-optimization or hand-tuning. ONA parameters generalize better across examples, due to lack of reliance on example-specific timings and learning rates:
1. ONA does not rely on a time-dependent hence implicitly example-dependent shrinking learning rate gamma.
2. ONA reduces motorbabbling by itself once its decisions become more reliable, and hence does not depend on a time-dependent reduction of alpha either.
3. High learning rates lead to the QLearner oscilating strongly in its state-actions mappings instead of refining an existing solution, hampering it from finding a good solution.
4. Low learning rate makes QLearner's learn slow, disqualifying it for online learning, additionally it hampers the learner from adapting to changes after the learning rate was already significantly reduced.
5. A too quick learning rate decay can hamper the QLearner from finding good mappings within a given timeframe.

These points raise the question what the perfect tradeoff between learning speed and success ratio after learning is. The answer to this is example-dependent, and whether learning speed is more important than converged success ratio or vice versa. In ONA and generally NARS implementations this tradeoff doesn't kick in in such a way due to NARS's ability to quantify uncertainty and measuring of evidence. This allows it to learn quickly while allowing to find good policies without depending on implicit example-specific parameter assumptions.

Recent comparisons resulted in the following values in the example demos running for 10/20K steps, which especially shows ONA's quicker adaptation:

QLearning: (Gamma=0.8, Lambda=0.1, Alpha=0.1)
```
Pong metrics: Hits=219 misses=363 ratio=0.376289 time=10001
Pong2 metrics: Hits=203 misses=135 ratio=0.600592 time=10001
Alien metrics: shots=3744 hits=2309 ratio=0.616720 time=20001
Cartpole metrics: successes=121.000000, failures=14939.000000, ratio=0.008035, time=10001
```
ONA: (default config)
```
Pong metrics: Hits=463 misses=107 ratio=0.812281 time=10001
Pong2 metrics: Hits=338 misses=4 ratio=0.988304 time=10001
Alien metrics: shots=4113 hits=3074 ratio=0.747386 time=20001
Cartpole metrics: successes=9887.000000, failures=115.000000, ratio=0.988502, time=10001
```

Example plot from two Pong variants which can be obtained with the scripts mentioned above, displayed for the first 5K steps which show the largest differences in behavior:

![ONA vs. QLearning](https://user-images.githubusercontent.com/8284677/98539357-177c9480-2284-11eb-9ed2-e74df91777fe.png)

![ONA vs. QLearning2](https://user-images.githubusercontent.com/8284677/98542824-6d077000-2289-11eb-9df8-2995d1e68a71.png)

This highlights ONA's quicker learning, allowing it to reach high success rates much earlier. Unfortunately, with the same parameters, the QLearner struggles to find a good state-action mapping in Cartpole in time.

![QL fail](https://user-images.githubusercontent.com/8284677/98542955-a7710d00-2289-11eb-8ca4-f86ac763ee47.png)

In the ONA Alien (a form of space invader) example, both systems learn quickly, here the results are more comparable, though once again ONA finds a good solution earlier. Within twice the time frame, in this case, QLearning ends up with a slightly better behavior for the chosen parameters.

![Alien comparison](https://user-images.githubusercontent.com/8284677/98543077-d5565180-2289-11eb-9559-2b1319e9c2d8.png)

## Distinguished properties of ONA

- Clearly, ONA demands more computational resources, for various reasons. First the correlations it mines are not only about reward as consequent. This allows it to learn temporal patterns even in the absence of reward / goal fulfillment. Second, correlating is not everything its inference is doing, and the general inference mechanisms have their cost.

- There is a similarity in both NARS and RL decision theories, in that actions are chosen which most likely will lead to the desired outcome or reward, though the calculations vary greatly. 

- Another key distinction is that in ONA goals can change, and there can be multiple of them.