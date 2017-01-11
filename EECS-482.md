Welcome to the Course_Log wiki!

## 1/9(threads):
1. 把程式執行抽象化成process，每個process會有多個thread或單個
2. thread共用(code, heap memory), 不共用(execution stack, program counter, general purpose register)
3. 三種模型：(1. one request at a time. 2. event-driven. 3. multithread) ，one request at a time 就是從小到大寫過的「非多線程程式」，一行一行跑，event-driven法工作放出去之後就不管了，等他做完自己會回傳，但是這樣要表述之前的執行狀態就很費資源，而且一但任何一件事情很長，就一定要切段完成。
反之，多線程的app就是把工作分很多thread，每個thread做不一樣的事情，用block來不會互相干擾，至於要怎麼在有限的硬體上面做這些事情，就是OS的事情了。


## 1/11 : 今天先把上次說到的thread教完.