This program uses RIPv2 to monitor the health of a network. The program is written in Java and does not require privileged access on Windows to run. (It may require privilege to listen on port 520 in UNIX).

Usage: `java -jar Route_Monitor.jar [ip-address subnet-mask]*`

Example: `java -jar Route_Monitor.jar 10.0.0.0 255.255.0.0 172.16.0.0 255.255.0.0 192.168.0.0 255.255.0.0 10.128.0.0 255.255.0.0 172.31.0.0 255.255.0.0`

Any size supernet can be monitored but the design focuses on /16's.

The backing data structure is a custom binary trie.

The implementation includes a handful of non-obvious features to reduce resource usage. Foremost, the program memoizes the size of the trie and its subtries on each insertion. A Swing Timer is used to refresh the panels every 500 milliseconds. The panels are not ordinarily redrawn if the subtrie size has not changed, but there is a 1/10 random chance that it will be redrawn anyways.

The second optimization is the use of subtries. Upon each panel refresh, the panel locates the subtrie holding the desired supernet, if any. If such a subtrie does not exist then the operation completes quickly. If it does then the program iterates over each IP address in the subtrie in in $\Theta(k-p)$ where $k=32$ (the size of an IPv4 address) and $p$ is the supernet prefix length.