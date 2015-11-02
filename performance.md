# cthreading performance

See also: [Profiling](profiling)

Presented here is the timing info for some benchmarks:

- whispers.py - creates 200 threads, each has a left and right queue. The thread reads from the previous thread's left queue, and writes to the next thread's right queue. During the test, it writes 5000 messages to the leftmost queue, and reads messages from the rightmost queue.

- threadpool.py - create 20 threads, all reading from a source queue, and writing to a destination queue. The test pushes 3000 numbers into the source queue and reads them from the destination queue, and repeat the test 200 times.

- sleepless.py - create 400 threads waiting on `Condition.wait()` with a 10 seconds timeout. Python 2 consumes lot of CPU because it implements `wait()` by polling.

Each machine is tested with Python 2 threading, Python 2 with pthreading and Python 2 with cthreading. Some machines are also tested with Python 3.

Limiting Python to a single CPU improves the performance radically for this benchmark.
On some machines the benchmarks were performed also when pinning the process to a single CPU.

## Lenovo T430s

- cpu: Intel(R) Core(TM) i7-3520M CPU @ 2.90GHz
- cores: 4
- os: Fedora 22
- python 2: 2.7.10
- python 3: 3.4.2

### whispers.py

```
$ time python whispers.py -m cthreading
real	0m4.445s
user	0m4.840s
sys     0m0.867s

$ time python3 whispers.py
real	0m18.348s
user	0m18.103s
sys     0m3.152s

$ time python whispers.py
real	0m21.628s
user	0m23.881s
sys     0m13.194s

$ time python whispers.py -m pthreading
real	0m30.421s
user	0m34.002s
sys     0m17.037s
```

### whispers.py (pinned to 1 cpu)
```
$ time taskset -c 1 python whispers.py -m cthreading
real	0m3.357s
user	0m3.074s
sys     0m0.282s

$ time taskset -c 1 python whispers.py
real	0m4.649s
user	0m4.520s
sys     0m0.130s

$ time taskset -c 1 python3 whispers.py
real	0m7.481s
user	0m7.455s
sys     0m0.028s

$ time taskset -c 1 python whispers.py -m pthreading
real	0m7.840s
user	0m7.584s
sys     0m0.258s
```

## DELL OptiPlex 9020

- cpu: Intel(R) Core(TM) i7-4770 CPU @ 3.40GHz
- cores: 8
- os: Fedora 22
- python 2: 2.7.10
- python 3: 3.4.2
- pypy: 2.4.0

```
$ time pypy whispers.py
real    0m2.032s
user    0m0.609s
sys     0m0.107s

$ time python whispers.py -m cthreading
real	0m2.664s
user	0m2.965s
sys     0m0.808s

$ time python3 whispers.py
real	0m9.664s
user	0m8.949s
sys     0m1.812s

$ time python whispers.py 
real	0m14.914s
user	0m16.986s
sys     0m12.690s

$ time python whispers.py -m pthreading
real	0m20.169s
user	0m23.062s
sys     0m17.022s
```

## lenovo-x3950 - RHEL 7.2

- cpu: Intel(R) Xeon(R) CPU E7-8880 v2 @ 2.50GHz
- cores: 240 (120 physical)
- os: RHEL 7.2
- python: 2.7.5

### whispers.py
```
$ time python whispers.py -m cthreading
real    0m4.780s
user    0m4.601s
sys     0m2.063s

$ time python whispers.py 
real    0m34.560s
user    0m33.908s
sys     0m28.453s

$ time python whispers.py -m pthreading
real    1m5.980s
user    1m5.937s
sys     0m55.117s
```
### whispers (pinned to 1 cpu)
```
$ time taskset -c 1 python whispers.py -m cthreading
real    0m3.389s
user    0m3.265s
sys     0m0.127s

$ time taskset -c 1 python whispers.py 
real    0m5.704s
user    0m5.232s
sys     0m0.469s

$ time taskset -c 1 python whispers.py -m pthreading
real    0m8.626s
user    0m8.515s
sys     0m0.119s
```
### threadpool.py
```
$ time python threadpool.py -m cthreading
real    0m21.262s
user    0m15.695s
sys     0m15.479s

$ time python threadpool.py 
real    0m50.943s
user    0m41.214s
sys     0m36.429s

$ time python threadpool.py -m pthreading
real    1m8.433s
user    0m59.069s
sys     0m33.001s
```
### threadpool.py (pinned to 1 cpu)
```
$ time taskset -c 1 python threadpool.py -m cthreading
real    0m3.776s
user    0m3.766s
sys     0m0.014s

$ time taskset -c 1 python threadpool.py 
real    0m6.426s
user    0m5.945s
sys     0m0.487s

$ time taskset -c 1 python threadpool.py -m pthreading
real    0m10.200s
user    0m10.154s
sys     0m0.057s
```
### sleepless.py
```
$ time python sleepless.py -m cthreading
real    0m10.238s
user    0m0.107s
sys     0m0.208s

$ time python sleepless.py 
real    0m10.313s
user    0m1.055s
sys     0m0.847s

$ time python sleepless.py -m pthreading
real    0m10.295s
user    0m0.160s
sys     0m0.246s
```
### sleepless.py (pinned to 1 cpu)
```
$ time taskset -c 1 python sleepless.py -m cthreading
real    0m10.247s
user    0m0.078s
sys     0m0.213s

$ time taskset -c 1 python sleepless.py 
real    0m10.282s
user    0m0.280s
sys     0m0.418s

$ time taskset -c 1 python sleepless.py -m pthreading
real    0m10.271s
user    0m0.095s
sys     0m0.232s
```

## lenovo-x3950 - RHEL 6.7

- cpu: Intel(R) Xeon(R) CPU E7-8880 v2 @ 2.50GHz
- cores: 240 (120 physical)
- os: RHEL 6.7
- python: 2.6.6

### whispers.py

```
$ time python whispers.py -m cthreading
real    0m5.988s
user    0m6.370s
sys     0m1.947s

$ time python whispers.py
real    1m22.355s
user    1m23.166s
sys     1m19.402s

$ time python whispers.py -m pthreading
real    1m50.184s
user    1m53.404s
sys     1m39.928s
```

### whispers.py (pinned to 1 cpu)

```
$ time taskset -c 1 python whispers.py -m cthreading
real    0m4.028s
user    0m3.591s
sys     0m0.438s

$ time taskset -c 1 python whispers.py
real    0m6.585s
user    0m5.981s
sys     0m0.608s

$ time taskset -c 1 python whispers.py -m pthreading
real    0m9.513s
user    0m8.761s
sys     0m0.760s
```

### threadpool.py

```
$ time python threadpool.py -m cthreading
real    0m28.950s
user    0m23.775s
sys     0m19.981s

$ time python threadpool.py
real    1m6.981s
user    1m1.734s
sys     0m46.659s

$ time python threadpool.py -m pthreading
real    0m59.755s
user    0m54.212s
sys     0m32.114s
```

### threadpool.py (pinned to 1 cpu)

```
$ time taskset -c 1 python threadpool.py -m cthreading
real    0m8.946s
user    0m6.242s
sys     0m2.711s

$ time taskset -c 1 python threadpool.py
real    0m12.724s
user    0m10.469s
sys     0m2.265s

$ time taskset -c 1 python threadpool.py -m pthreading
real    0m14.768s
user    0m12.195s
sys     0m2.585s
```

### sleepless.py

```
$ time python sleepless.py -m cthreading
real    0m10.278s
user    0m0.094s
sys     0m0.261s

$ time python sleepless.py
real    0m10.373s
user    0m1.248s
sys     0m1.569s

$ time python sleepless.py -m pthreading
real    0m10.333s
user    0m0.172s
sys     0m0.277s
```

### sleepless.py (pinned to 1 cpu)

```
$ time taskset -c 1 python sleepless.py -m cthreading
real    0m10.256s
user    0m0.078s
sys     0m0.216s

$ time taskset -c 1 python sleepless.py
real    0m10.282s
user    0m0.308s
sys     0m0.411s

$ time taskset -c 1 python sleepless.py -m pthreading
real    0m10.275s
user    0m0.099s
sys     0m0.224s
```

## IBM POWER S822L (upsteam python)

- cpu: POWER8E (raw), altivec supported
- cores: 152
- os: RHEL 7.2
- python: 2.7.10+
- python3: 3.6.0a0

### whispers.py

```
# time ../cpython/python whispers.py -m cthreading (python 2.7.10+ with cthreading)
real    0m4.809s
user    0m4.288s
sys     0m1.512s

# time ../cpython/python whispers.py (python 3.6.0a0 with thread-condition)
real    0m5.203s
user    0m4.912s
sys     0m0.613s

# time ../cpython/python whispers.py (python 3.6.0a0)
real    0m11.786s
user    0m10.923s
sys     0m1.509s

# time ../cpython/python whispers.py (python 2.7.10+)
real    0m23.077s
user    0m18.524s
sys     0m17.904s

# time ../cpython/python whispers.py -m pthreading (python 2.7.10+ with pthreading)
real    0m34.609s
user    0m28.547s
sys     0m24.759s
```

### threadpool.py

```
# time ../cpython/python threadpool.py (python 3.6.0a0 with thread-condition)
real    0m9.588s
user    0m7.863s
sys     0m3.522s

# time ../cpython/python threadpool.py -m cthreading (python 2.7.10+ with cthreading)
real    0m11.273s
user    0m8.510s
sys     0m6.570s

# time ../cpython/python threadpool.py (python 3.6.0a0)
real    0m18.332s
user    0m15.657s
sys     0m5.463s

# time ../cpython/python threadpool.py (python 2.7.10+)
real    0m26.310s
user    0m20.807s
sys     0m16.514s

# time ../cpython/python threadpool.py -m pthreading (python 2.7.10+ with pthreading)
real    0m29.761s
user    0m24.794s
sys     0m13.554s
```

### sleepless.py

```
# time ../cpython/python sleepless.py -m cthreading (python 2.7.10+ with cthreading)
real    0m10.050s
user    0m0.054s
sys     0m0.018s

# time ../cpython/python sleepless.py (python 3.6.0a0  with thread-condition)
real    0m10.062s
user    0m0.026s
sys     0m0.052s

# time ../cpython/python sleepless.py (python 3.6.0a0)
real    0m10.068s
user    0m0.060s
sys     0m0.024s

# time ../cpython/python sleepless.py -m pthreading (python 2.7.10+ with pthreading)
real    0m10.084s
user    0m0.078s
sys     0m0.033s

# time ../cpython/python sleepless.py (python 2.7.10+)
real    0m10.074s
user    0m0.345s
sys     0m0.162s
```


## IBM POWER S822L (system python)

- cpu: POWER8E (raw), altivec supported
- cores: 152
- os: RHEL 7.2
- python: 2.7.5

### whispers.py

```
# time python whispers.py -m cthreading
real    0m5.421s
user    0m5.132s
sys     0m1.273s

# time python whispers.py
real    0m21.949s
user    0m18.373s
sys     0m15.217s

# time python whispers.py -m pthreading
real    0m35.771s
user    0m29.316s
sys     0m23.688s
```

### threadpool.py

```
# time python threadpool.py -m cthreading
real    0m11.553s
user    0m9.385s
sys     0m5.494s

# time python threadpool.py
real    0m33.073s
user    0m26.543s
sys     0m18.996s

# time python threadpool.py -m pthreading
real    0m38.612s
user    0m31.262s
sys     0m17.284s
```

### sleepless.py

```
# time python sleepless.py -m cthreading
real    0m10.054s
user    0m0.055s
sys     0m0.022s

# time python sleepless.py -m pthreading
real    0m10.078s
user    0m0.105s
sys     0m0.011s

# time python sleepless.py
real    0m10.081s
user    0m0.351s
sys     0m0.199s
```


## Untitled Server

- cpu: Intel(R) Xeon(R) CPU E5-4620 0 @ 2.20GHz
- cores: 64
- os: RHEL 7
- python: 2.7.5

### whispers.py
```
$ time python whispers.py -m cthreading
real    0m6.223s
user    0m5.824s
sys     0m2.427s

$ time python whispers.py
real    0m40.824s
user    0m35.608s
sys     0m33.613s

$ time python whispers.py -m pthreading
real    0m57.119s
user    0m51.028s
sys     0m42.572s
```
### threadpool.py
```
$ time python threadpool.py -m cthreading
real    0m17.513s
user    0m14.525s
sys     0m9.974s

$ time python threadpool.py
real    0m44.636s
user    0m39.908s
sys     0m30.578s

$ time python threadpool.py -m pthreading
real    0m54.032s
user    0m47.361s
sys     0m26.339s
```
### sleepless.py
```
$ time python sleepless.py -m cthreading
real    0m10.123s
user    0m0.085s
sys     0m0.112s

$ time python sleepless.py -m pthreading
real    0m10.175s
user    0m0.159s
sys     0m0.121s

$ time python sleepless.py
real    0m10.194s
user    0m1.275s
sys     0m0.927s
```
