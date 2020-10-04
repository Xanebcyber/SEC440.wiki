Problem 1: VyOs Portforwarding was unfortunately a challenging point
Solution 1: The solution of the Portforwarding issue was ensuring that the nat destination rule was correct and the vrrp setup was done correctly

Problem 2: The second problem was the information of the vrrp and the odd glitch of both systems being master on OPT
Solution 2: The solution of the vrrp was the ensure that both were correct. There was no solution found fot eh OPT glitch as of yet.

Problem 3: The third problem was the load balancing of the ha systems
Solution 3: This was solved by editing the config files to ensure there were no errors in the config files, this was done using the debug command.

Problem 4: The final issue so far is the issue of the cluster on mariadb galera cluster not having any hosts. 
Solution 4: There currently is not a found solution for this issue.
