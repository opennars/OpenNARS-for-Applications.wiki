Current state, master:

```
tc@box:~/OpenNARS-for-Applications$ python3.6 evaluation.py 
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

Narsese integration tests successful!

Q&A metrics for test ./examples/english/story3.english
Average answer time = 82.5
Average answer confidence = 0.5894055
Combined loss = 33.87404625

Q&A metrics for test ./examples/english/story2.english
Average answer time = 515.0
Average answer confidence = 0.596314
Combined loss = 207.89829

Q&A metrics for test ./examples/english/story1.english
Average answer time = 38.5
Average answer confidence = 0.597363
Combined loss = 15.5015245

English integration tests successful!

Q&A metrics global
Average answer time = 1075.3333333333333
Average answer confidence = 0.5441336666666667
Combined loss = 490.2082637777777

Q&A answer rate global
Total questions = 47.0
Correctly answered ones = 43.0
Answer ratio = 0.9148936170212766

Now running procedure learning examples for 10K iterations each:
Pong metrics: Hits=482 misses=99 ratio=0.829604 time=29473
Pong2 metrics: Hits=307 misses=33 ratio=0.902941 time=15061
Alien metrics: shots=1230 hits=1147 ratio=0.932520 time=14572

Procedure learning metrics done
```

Note: successful tests without metrics are not printed, but if they fail they would appear.