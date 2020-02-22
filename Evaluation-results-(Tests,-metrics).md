Current state, master:

```
<<NAR Follow test successful goods=502 bads=2 ratio=0.996032

System tests successful!

Now running Q&A experiments:

Q&A stress test results for test ./examples/nal/example1.nal
Total questions = 20.0
Correctly answered ones = 16.0
Answer ratio = 0.8

Narsese integration tests successful!

Q&A metrics for test ./examples/english/story3.english
Average answer time = 51.0
Average answer confidence = 0.5894055
Combined loss = 20.940319499999998

Q&A metrics for test ./examples/english/story2.english
Average answer time = 514.0
Average answer confidence = 0.596314
Combined loss = 207.49460399999998

Q&A metrics for test ./examples/english/story1.english
Average answer time = 27.5
Average answer confidence = 0.597363
Combined loss = 11.0725175

English integration tests successful!

Q&A metrics global
Average answer time = 197.5
Average answer confidence = 0.5943608333333333
Combined loss = 80.11373541666667

Q&A answer rate global
Total questions = 35.0
Correctly answered ones = 31.0
Answer ratio = 0.8857142857142857

Now running procedure learning examples for 10K iterations each:
Pong metrics: Hits=498 misses=85 ratio=0.854202 time=29586
Pong2 metrics: Hits=311 misses=31 ratio=0.909357 time=15157
Alien metrics: shots=1772 hits=1703 ratio=0.961061 time=16688

Procedure learning metrics done
```

Note: successful tests without metrics are not printed, but if they fail they would appear.