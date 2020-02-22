For scientific experiments, Python in combination with Jupyter notebooks is a good way to produce reproducable and beautifully presented results.

OpenNARS for Applications can easily be hooked up to a Jupyter Notebook, just include the NAR binary (and Cygwin1.dll on Windows) into the project directory:

![Jupyter NAR](https://user-images.githubusercontent.com/8284677/75100096-7041bb00-5597-11ea-9032-5f8b6454667e.png)


**Connection with NARS, plus a way to add input to the system**

```
from subprocess import Popen, PIPE, STDOUT
import threading, time
NAR = Popen(["NAR","shell"], stdin=PIPE, stdout=PIPE)
NAR.stdin.write("*volume=0\n")
def output_thread():
    global Running
    Running = True
    while Running:
        print(NAR.stdout.readline().decode('UTF-8'))
threading.Thread(target=receive_thread).start()
def NAR_AddInput(narsese):
    NAR.stdin.write(narsese + "\n")
```

**Example usage**

```
NAR_AddInput("<a --> b>.")
NAR_AddInput("<b --> c>.")
NAR_AddInput("<a --> c>?")
```

**Abort connection with NARS**

```
Running = False 
NAR.kill()
```

