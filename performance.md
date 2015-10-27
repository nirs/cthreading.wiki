# cthreading performance

See also: [Profiling](profiling)

Here are timing info for the whispers.py benchmark. This benchmark creates 200 threads,
each has a left and right queues. The tread read from the previous thread left queue,
and write to the next thread right queue. During the test, we write 5000 messages to
the leftmost queue, and read messages from the rightmost queue.

Each machine is tested with Python 2 threading, Python 3 threading, Python 2 with pthreading
and Python 2 with cthreading.

## Lenovo T430s

- cpu: Intel(R) Core(TM) i7-3520M CPU @ 2.90GHz
- cores: 4
- os: Fedora 22
- python 2: 2.7.10
- python 3: 3.4.2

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
## CPU Afinity

Limiting Python to single cpu improve the performance radically for this benchmark.
Here is the same run on the Lenovo T430s using taskset to ping the program to cpu 1.

cthreading gives about 30% improvement, which should not be significant in a real
application.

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