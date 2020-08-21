Current state, master:

```
tc@box:~/MERGED/OpenNARS-for-Applications$ python3.6 evaluation.py 
<<NAR Follow test successful goods=506 bads=6 ratio=0.988281

System tests successful!

Now running Q&A experiments:

Q&A metrics for test ./examples/nal/symmetry.nal
Average answer time = 6130.0
Average answer confidence = 0.809183
Combined loss = 1169.70821

Q&A metrics for test ./examples/nal/school.nal
Average answer time = 140.5
Average answer confidence = 0.22967900000000002
Combined loss = 108.2301005

Q&A stress test results for test ./examples/nal/example1.nal
Total questions = 20.0
Correctly answered ones = 16.0
Answer ratio = 0.8

Q&A metrics for test ./examples/nal/asthma.nal
Average answer time = 184.0
Average answer confidence = 0.7416662500000001
Combined loss = 47.53340999999998

Narsese integration tests successful!

Q&A metrics for test ./examples/english/story3.english
Average answer time = 82.5
Average answer confidence = 0.5894055
Combined loss = 33.87404625

Q&A metrics for test ./examples/english/story2.english
Average answer time = 564.0
Average answer confidence = 0.5644325
Combined loss = 245.66007

Q&A metrics for test ./examples/english/story1.english
Average answer time = 531.0
Average answer confidence = 0.543337
Combined loss = 242.488053

English integration tests successful!

Q&A metrics global
Average answer time = 730.9230769230769
Average answer confidence = 0.586888923076923
Combined loss = 301.9524194556214

Q&A answer rate global
Total questions = 51.0
Correctly answered ones = 47.0
Answer ratio = 0.9215686274509803

Now running procedure learning examples for 10K iterations each:
Pong metrics: Hits=444 misses=122 ratio=0.784452 time=29201
Pong2 metrics: Hits=297 misses=44 ratio=0.870968 time=15252
Alien metrics: shots=1728 hits=1570 ratio=0.908565 time=16410
Cartpole metrics: successes=9701.000000, failures=316.000000, ratio=0.968454
Robot metrics: time=1000 moves=247 move_success_ratio=0.247000 eaten=45 reasonerStep=3767

Procedure learning metrics done
```

Note: successful tests without metrics are not printed, but if they fail they would appear.