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
Average answer time = 51.5
Average answer confidence = 0.5894055
Combined loss = 21.14561675

Q&A metrics for test ./examples/english/story2.english
Average answer time = 512.0
Average answer confidence = 0.596314
Combined loss = 206.687232

Q&A metrics for test ./examples/english/story1.english
Average answer time = 26.0
Average answer confidence = 0.5481845
Combined loss = 11.747203

English integration tests successful!

Q&A metrics global
Average answer time = 196.5
Average answer confidence = 0.5779679999999999
Combined loss = 82.92928800000001

Q&A answer rate global
Total questions = 35.0
Correctly answered ones = 31.0
Answer ratio = 0.8857142857142857

Now running procedure learning examples for 10K iterations each:
Pong metrics: Hits=488 misses=97 ratio=0.834188 time=29538
Pong2 metrics: Hits=159 misses=187 ratio=0.459538 time=15005
Alien metrics: shots=1804 hits=1754 ratio=0.972284 time=16742

Procedure learning metrics done
```

Note: successful tests without metrics are not printed, but if they fail they would appear.