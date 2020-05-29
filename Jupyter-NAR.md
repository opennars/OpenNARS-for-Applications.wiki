**UPDATE: Use misc/Python/NAR.py instead, see [Misc Scripts](https://github.com/opennars/OpenNARS-for-Applications/wiki/Misc-Scripts)**

For scientific experiments, Python in combination with Jupyter notebooks is a good way to produce reproducable and beautifully presented results.

OpenNARS for Applications can easily be hooked up to a Jupyter Notebook, just include the NAR binary (and Cygwin1.dll on Windows) into the project directory:

![Jupyter NAR](https://user-images.githubusercontent.com/8284677/75100266-65882580-5599-11ea-8211-ca38c61d79b6.png)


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
threading.Thread(target=output_thread).start()
def NAR_AddInput(narsese):
    NAR.stdin.write(narsese + "\n")
```

**Python3 version**
```
import pexpect
import threading, time
NAR = pexpect.spawn('NAR shell')
NAR.sendline("*volume=0")
def output_thread():
    global Running
    Running = True
    while Running:
        print(NAR.readline().strip())
threading.Thread(target=output_thread).start()
def NAR_AddInput(narsese):
    NAR.sendline(narsese)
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

**Python 3 version synchronized without thread usage**
```
import pexpect
NAR = pexpect.spawn('./NAR shell')
def NAR_GetOutput():
    NAR.sendline("0")
    NAR.expect("done with 0 additional inference steps.")
    return "\n".join([a.strip().decode("utf-8") for a in NAR.before.split(b'\n')][2:-3])
def NAR_AddInput(narsese):
    NAR.sendline(narsese)
    return NAR_GetOutput()
def NAR_Exit():
    NAR.sendline("quit")
NAR_AddInput("*volume=100")

print(NAR_AddInput("<a --> b>."))
print(NAR_AddInput("<b --> c>."))
NAR_Exit()
```

**Python3 with structured output**

```
import pexpect
NAR = pexpect.spawn('./NAR shell')
def NAR_GetOutput():
    NAR.sendline("0")
    NAR.expect("done with 0 additional inference steps.")
    lines = [a.strip().decode("utf-8") for a in NAR.before.split(b'\n')][2:-3]
    executions = [l for l in lines if l.startswith('^')]
    inputs = [l.split("Input: ")[1] for l in lines if l.startswith('Input:')]
    derivations = [l.split("Derived: ")[1] for l in lines if l.startswith('Derived:')]
    answers = [l.split("Answer: ")[1] for l in lines if l.startswith('Answer:')]
    return {"input": inputs, "derivations": derivations, "answers": answers, "executions": executions}
def NAR_AddInput(narsese):
    NAR.sendline(narsese)
    return NAR_GetOutput()
def NAR_Exit():
    NAR.sendline("quit")
NAR_AddInput("*volume=100")

print(NAR_AddInput("<a --> b>."))
print(NAR_AddInput("<b --> c>."))
print(NAR_AddInput("<a --> c>?"))
NAR_Exit()
```

