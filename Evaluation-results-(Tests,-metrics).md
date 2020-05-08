Current state, master:

```
tc@box:~/OpenNARS-for-Applications$ python3 evaluation.py 
<<NAR Follow test successful goods=542 bads=42 ratio=0.928082

System tests successful!

Now running Q&A experiments:

Q&A metrics for test ./examples/nal/symmetry.nal
Average answer time = 8125.0
Average answer confidence = 0.87168
Combined loss = 1042.6

Q&A metrics for test ./examples/nal/school.nal
Average answer time = 140.5
Average answer confidence = 0.22967900000000002
Combined loss = 108.2301005

Q&A stress test results for test ./examples/nal/example1.nal
Total questions = 20.0
Correctly answered ones = 16.0
Answer ratio = 0.8

Q&A metrics for test ./examples/nal/asthma.nal
Average answer time = 242.75
Average answer confidence = 0.7416662500000001
Combined loss = 62.71051781249998

Narsese integration tests successful!

Q&A metrics for test ./examples/english/story1.english
Average answer time = 38.5
Average answer confidence = 0.597363
Combined loss = 15.5015245

Q&A metrics for test ./examples/english/story3.english
Average answer time = 82.5
Average answer confidence = 0.5894055
Combined loss = 33.87404625

Q&A metrics for test ./examples/english/story2.english
Average answer time = 515.0
Average answer confidence = 0.596314
Combined loss = 207.89829

English integration tests successful!

Q&A metrics global
Average answer time = 819.1538461538462
Average answer confidence = 0.6049129230769231
Combined loss = 323.6370986272189

Q&A answer rate global
Total questions = 51.0
Correctly answered ones = 47.0
Answer ratio = 0.9215686274509803

Now running procedure learning examples for 10K iterations each:
Pong metrics: Hits=482 misses=99 ratio=0.829604 time=29473
Pong2 metrics: Hits=307 misses=33 ratio=0.902941 time=15061
Alien metrics: shots=1230 hits=1147 ratio=0.932520 time=14572

Procedure learning metrics done
```

Note: successful tests without metrics are not printed, but if they fail they would appear.