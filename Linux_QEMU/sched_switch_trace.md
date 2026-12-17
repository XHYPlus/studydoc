# head -n 50 trace
# tracer: nop
#
# entries-in-buffer/entries-written: 282/282   #P:8
#
#                                _-----=> irqs-off/BH-disabled
#                               / _----=> need-resched
#                              | / _---=> hardirq/softirq
#                              || / _--=> preempt-depth
#                              ||| / _-=> migrate-disable
#                              |||| /     delay
#           TASK-PID     CPU#  |||||  TIMESTAMP  FUNCTION
#              | |         |   |||||     |         |
            bash-141     [002] d....    88.420166: sched_switch: prev_comm=bash prev_pid=141 prev_prio=120 prev_state=S ==> next_comm=swapper/2 next_pid=0 next_prio=120
          <idle>-0       [001] d....    88.420227: sched_switch: prev_comm=swapper/1 prev_pid=0 prev_prio=120 prev_state=R ==> next_comm=rcu_sched next_pid=15 next_prio=120
       rcu_sched-15      [001] d....    88.422363: sched_switch: prev_comm=rcu_sched prev_pid=15 prev_prio=120 prev_state=I ==> next_comm=swapper/1 next_pid=0 next_prio=120
          <idle>-0       [001] d....    88.439331: sched_switch: prev_comm=swapper/1 prev_pid=0 prev_prio=120 prev_state=R ==> next_comm=rcu_sched next_pid=15 next_prio=120
       rcu_sched-15      [001] d....    88.439453: sched_switch: prev_comm=rcu_sched prev_pid=15 prev_prio=120 prev_state=I ==> next_comm=swapper/1 next_pid=0 next_prio=120
          <idle>-0       [004] d....    88.499451: sched_switch: prev_comm=swapper/4 prev_pid=0 prev_prio=120 prev_state=R ==> next_comm=kworker/4:1 next_pid=68 next_prio=120
     kworker/4:1-68      [004] d....    88.499908: sched_switch: prev_comm=kworker/4:1 prev_pid=68 prev_prio=120 prev_state=I ==> next_comm=swapper/4 next_pid=0 next_prio=120
          <idle>-0       [007] d....    88.569366: sched_switch: prev_comm=swapper/7 prev_pid=0 prev_prio=120 prev_state=R ==> next_comm=haveged next_pid=134 next_prio=120
         haveged-134     [007] d....    88.569641: sched_switch: prev_comm=haveged prev_pid=134 prev_prio=120 prev_state=S ==> next_comm=swapper/7 next_pid=0 next_prio=120
          <idle>-0       [000] d....    88.919464: sched_switch: prev_comm=swapper/0 prev_pid=0 prev_prio=120 prev_state=R ==> next_comm=kworker/0:0 next_pid=8 next_prio=120
     kworker/0:0-8       [000] d....    88.919617: sched_switch: prev_comm=kworker/0:0 prev_pid=8 prev_prio=120 prev_state=I ==> next_comm=swapper/0 next_pid=0 next_prio=120
          <idle>-0       [000] d....    89.139465: sched_switch: prev_comm=swapper/0 prev_pid=0 prev_prio=120 prev_state=R ==> next_comm=kworker/0:0 next_pid=8 next_prio=120
     kworker/0:0-8       [000] d....    89.140106: sched_switch: prev_comm=kworker/0:0 prev_pid=8 prev_prio=120 prev_state=I ==> next_comm=swapper/0 next_pid=0 next_prio=120
          <idle>-0       [002] d....    89.140411: sched_switch: prev_comm=swapper/2 prev_pid=0 prev_prio=120 prev_state=R ==> next_comm=kworker/2:1 next_pid=142 next_prio=120
     kworker/2:1-142     [002] d....    89.140594: sched_switch: prev_comm=kworker/2:1 prev_pid=142 prev_prio=120 prev_state=I ==> next_comm=swapper/2 next_pid=0 next_prio=120
          <idle>-0       [004] d....    89.549316: sched_switch: prev_comm=swapper/4 prev_pid=0 prev_prio=120 prev_state=R ==> next_comm=kworker/4:1 next_pid=68 next_prio=120
     kworker/4:1-68      [004] d....    89.549805: sched_switch: prev_comm=kworker/4:1 prev_pid=68 prev_prio=120 prev_state=I ==> next_comm=swapper/4 next_pid=0 next_prio=120
          <idle>-0       [002] d....    90.019531: sched_switch: prev_comm=swapper/2 prev_pid=0 prev_prio=120 prev_state=R ==> next_comm=kworker/2:1 next_pid=142 next_prio=120
     kworker/2:1-142     [002] d....    90.019684: sched_switch: prev_comm=kworker/2:1 prev_pid=142 prev_prio=120 prev_state=I ==> next_comm=swapper/2 next_pid=0 next_prio=120
          <idle>-0       [000] d....    90.099487: sched_switch: prev_comm=swapper/0 prev_pid=0 prev_prio=120 prev_state=R ==> next_comm=kworker/0:0 next_pid=8 next_prio=120
     kworker/0:0-8       [000] d....    90.099609: sched_switch: prev_comm=kworker/0:0 prev_pid=8 prev_prio=120 prev_state=I ==> next_comm=swapper/0 next_pid=0 next_prio=120
          <idle>-0       [004] d....    90.109070: sched_switch: prev_comm=swapper/4 prev_pid=0 prev_prio=120 prev_state=R ==> next_comm=kworker/4:1 next_pid=68 next_prio=120
     kworker/4:1-68      [004] d....    90.109161: sched_switch: prev_comm=kworker/4:1 prev_pid=68 prev_prio=120 prev_state=I ==> next_comm=swapper/4 next_pid=0 next_prio=120
          <idle>-0       [007] d....    90.579315: sched_switch: prev_comm=swapper/7 prev_pid=0 prev_prio=120 prev_state=R ==> next_comm=haveged next_pid=134 next_prio=120
         haveged-134     [007] d....    90.579590: sched_switch: prev_comm=haveged prev_pid=134 prev_prio=120 prev_state=S ==> next_comm=swapper/7 next_pid=0 next_prio=120
          <idle>-0       [004] d....    90.579620: sched_switch: prev_comm=swapper/4 prev_pid=0 prev_prio=120 prev_state=R ==> next_comm=kworker/4:1 next_pid=68 next_prio=120
     kworker/4:1-68      [004] d....    90.580017: sched_switch: prev_comm=kworker/4:1 prev_pid=68 prev_prio=120 prev_state=I ==> next_comm=swapper/4 next_pid=0 next_prio=120
          <idle>-0       [000] d....    91.139374: sched_switch: prev_comm=swapper/0 prev_pid=0 prev_prio=120 prev_state=R ==> next_comm=kworker/0:0 next_pid=8 next_prio=120
     kworker/0:0-8       [000] d....    91.139526: sched_switch: prev_comm=kworker/0:0 prev_pid=8 prev_prio=120 prev_state=I ==> next_comm=swapper/0 next_pid=0 next_prio=120
          <idle>-0       [004] d....    91.388672: sched_switch: prev_comm=swapper/4 prev_pid=0 prev_prio=120 prev_state=R ==> next_comm=kworker/4:1 next_pid=68 next_prio=120
     kworker/4:1-68      [004] d....    91.388733: sched_switch: prev_comm=kworker/4:1 prev_pid=68 prev_prio=120 prev_state=I ==> next_comm=swapper/4 next_pid=0 next_prio=120
          <idle>-0       [004] d....    91.619080: sched_switch: prev_comm=swapper/4 prev_pid=0 prev_prio=120 prev_state=R ==> next_comm=kworker/4:1 next_pid=68 next_prio=120
     kworker/4:1-68      [004] d....    91.619751: sched_switch: prev_comm=kworker/4:1 prev_pid=68 prev_prio=120 prev_state=I ==> next_comm=swapper/4 next_pid=0 next_prio=120
          <idle>-0       [004] d....    91.699188: sched_switch: prev_comm=swapper/4 prev_pid=0 prev_prio=120 prev_state=R ==> next_comm=kworker/4:1 next_pid=68 next_prio=120
     kworker/4:1-68      [004] d....    91.699249: sched_switch: prev_comm=kworker/4:1 prev_pid=68 prev_prio=120 prev_state=I ==> next_comm=swapper/4 next_pid=0 next_prio=120
          <idle>-0       [000] d....    92.099518: sched_switch: prev_comm=swapper/0 prev_pid=0 prev_prio=120 prev_state=R ==> next_comm=kworker/0:0 next_pid=8 next_prio=120
     kworker/0:0-8       [000] d....    92.099701: sched_switch: prev_comm=kworker/0:0 prev_pid=8 prev_prio=120 prev_state=I ==> next_comm=swapper/0 next_pid=0 next_prio=120
          <idle>-0       [007] d....    92.589111: sched_switch: prev_comm=swapper/7 prev_pid=0 prev_prio=120 prev_state=R ==> next_comm=haveged next_pid=134 next_prio=120
# 


