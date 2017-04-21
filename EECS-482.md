
## 1/9(threads):
1. 把程式執行抽象化成process，每個process會有多個thread或單個
2. thread共用(code, heap memory), 不共用(execution stack, program counter, general purpose register)
3. 三種模型：(1. one request at a time. 2. event-driven. 3. multithread) ，one request at a time 就是從小到大寫過的「非多線程程式」，一行一行跑，event-driven法工作放出去之後就不管了，等他做完自己會回傳，但是這樣要表述之前的執行狀態就很費資源，而且一但任何一件事情很長，就一定要切段完成。
反之，多線程的app就是把工作分很多thread，每個thread做不一樣的事情，用block來不會互相干擾，至於要怎麼在有限的硬體上面做這些事情，就是OS的事情了。
多線程一般來說比較主流，但是託管還是會有overhead等等小資源的浪費，所以要榨乾最後一絲效能，就還是會全部自己管，當然，自己有自己的一套，也可以不用託管OS，這也是一個目的(flexiblity)。
4. The ordering of events is nondeterministic. More importantly, to determine possible sequence, we have to ask which operation is **atomic**


## 1/11 (lock): 
0. 今天先把上次說到的thread教完。
1. 若thread彼此之間獨立，那完成順序不重要，但反之，則重要。(買牛奶)。
2. 狀況零：完全各自為政，那會共同進入買牛奶這個程序，導致家中有太多牛奶。
3. 狀況一：買牛奶會先貼紙條，但是兩方都進入看紙條，對方都沒貼，則都去買牛奶。
4. 狀況二：貼自己的紙條後看到沒對方紙條紙條，就出動買牛奶，但是如果同時進入看到對方的紙條，就都不會去買。
5. 狀況三：如果對方貼了紙條，其中一方就會卡在那邊一直看(busy waiting)，此時對方會把紙條收走，讓卡住的一方出動，這樣ok，只是會一直待在那
邊浪費資源。
6. lock，一方茶看牛奶狀況並出門購買時，對方無權進行這個步驟，則確保不會多買。
7. 把lock移動到查看紙條這個比較簡單的步驟。

## 1/13 Discussion:
1. GDB : tb
2. Git : reset commit
3. Makefile: wildcards, PHONY
4. static variable: 

## 1/18(cont. on synch):
1. thread-safe thread: lock at the very start.
2. protect the invariant(在改變資料的時候會有一些破壞資料型態的時刻，比如說，queue是一個串一個，尾端接NULL，但是如果先接上新的尾端，還沒接NULL，這時候資料型態不健全，此時不能讓其他人進來，換言之，如果沒有人能改變資料，就不用lock，因為資料總是健全的).
3. Trust no one. 任何lock之前確信的事情，一旦unlock之後都不再可靠。
4. 即便你一確定，馬上伸手去拿lock，拿到的時候，情況還是可能跟上一行不一樣了。
5. 瞬拿瞬放其實是對的，只是又再次busy waiting.
6. sloth wake up: 再叫別人叫我之前，別人已經先收信過了。
7. condition variables. 以前lock是先搶先贏，現在不是了。
8. wait() 因為裡面有unlock，在離開前還是要維持資料的健全性。
9. 即便才剛被叫醒，還是要再確認要不要再回去睡。

## 1/23(Monitor, design flow)
1. Mesa vs Hoare.
3. 不同等級的lock，在讀寫的case裡面，在APP眼中，readerstart(),writerStart()是lock，但其實，在start裡面，已經unlock了。
4. broadcast，因為閱讀可以同時進行，所以broadcast 是不錯的
5. 有時候為了簡單性，不壓榨最後一絲效能

## 1/25(Cont. on monitors. semaphores)
1. starvation, even in fair game.
2. semaphores: one primitive for both types. 非負計數器
3. mutex: binary semaphore: 設1打0
4. smeaphore實例：thread不能超過核心數
5. 可以實作A等B
6. 回到可樂機，核心就是要保護(non thread safe method)
7. 要設上界，就算 電洞吧
8. 在用mutex實作的時候，如果signal 和 sleep 同時發生，會一睡不起，但是semaphore因為可以一直去查看，現在是0，等下就不是0了，就起床了，這是因為semaphore有state.
9. 粗暴的一對一轉換，自己down等別人up你
10. local 沒有結束，所以local 沒有銷毀，還比new 快.

## 1/30（impl）
1. 創造新線程，並且執行，但是可能有人有執行的條件
2. 那就有人可以跑，有人要等，但是即便條件成立，也不見得有CPU可以跑
3. 於是，即便可以跑，也只是進入等待執行，等候別人叫他來跑。blocked, ready
4. 要知道自己被阻擋，也要跑了才知道。
5. 切換程式之間，只儲存program counter, stack pointer.
6. internal event: thread 自身參與的事物（lock,wait,cout,yield）
7. external event: 防止thread 自嗨太久的外部指令（interrupt）(it's a hardware event).
8. 沒有待辦事項，cpu會進入low power mode.

## 2/1 (lock impl)
1. 實作atomic步驟，其實就是disable interrupt
2. 但是，你在等待的時候，還是要釋放interrupts權
3. handoff:為了效率，以及人人有機會輪到
4. 換到新thread之前，不能enable interrupt，但是換到的時候，一定要可以interrupt，不然使用者code爛掉就出不來。

### invariant 是由轉換前後兩條線一起完成的

5. guard: 換到別人還比較沒效率，就在那邊空轉幾圈就好了。

## 2/3 Discussion(impl, pointer to implementation)
1. abstract out the implemetation
2. After changing, just compile the impl.o ,not need to compile cat.o

## 2/6 Deadlock:
1. wait for graph.
2. ignore, detect and fix, prevent.
3. 最常見的是ignore，因為被鎖住的人不佔資源，就直接無視，是使用者的責任。
4. detect and fix，kill another philosopher, but the state would be left bad. Database can rollback easily, but OS cannot undo things done. 
5. CPU should not be preemptable, but when interrupt is enabled, it is.
6. 解決deadlock，不見得解決starvation，deadlock \in starvation
7. prevent: 取資源有順序，沒取到第一資源者，就直接啥事都沒做
8. deadlock成因：資源有限，資源收不回，資源不全者無法做事，
9. banker: 剩下的錢至少可以滿足一個人，而他完成之後，剩下的錢還是足夠某人，一直到所有人都總有一天可以完成。
10.我能保守估計，但是所有人都保守估計，銀行誰也不借。

## 2/8 scheduling
1. throughput v.s. response time.
2. FCFS, Round robin, STCF
3. FCFS比ROUND ROBIN response time差
4. priority, proportional share(預約部分)
5. EDF （worst case）

# Midterm

## 2/13 memory
1. 虛擬化加大，加保護，彼此獨立
2. 單線程（全換）->多線程
3. linker loader，動態換算， 不安全
4. 在組織語言中，不能任意進入一個pointer，因此檢查比較方便
5.  乾脆動態給
6. base and bound: 無法加大，區段化，不易分享
7. segmentation: process has multiple segs 
8. paging
9. TLB 
10. proj3...
11. Thrashing

3/8 
disk : multi-level indexed files
3/22
transaction models:
1. logging
2. journaling
3. log-structured.  

4/3 dist sys
1. race condition. 
2. lamport clock 