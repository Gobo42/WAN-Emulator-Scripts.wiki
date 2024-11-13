tc qdisc add dev ens19 root handle 1: prio priomap 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2
tc qdisc ls
tc qdisc add dev eth0 parent 1:1 handle 10: netem delay 150ms 30ms
tc qdisc add dev ens19 parent 1:1 handle 10: netem delay 150ms 30ms
tc qdisc ls
tc filter add dev ens19 protocol ip patent 1:0 prio 1 u32 match ip dst 4.2.2.2/32 flowid 1:1
tc filter add dev ens19 protocol ip parent 1:0 prio 1 u32 match ip dst 4.2.2.2/32 flowid 1:1
tc filter ls
tc filter show
tc filter show dev ens19
tc filter del dev ens19 protocol ip parent 1:0 prio 1 u32 match ip dst 4.2.2.2/32 flowid 1:1