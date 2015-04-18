#How to use my tool
You can input any Boolean expression in the first textbox, and then simply click the “submit” button. Now you can get the polysilicon sequence and the netlist of the optimal layout shown in the following.

![](https://github.com/ZhenshenQiu/Greedy-Routing-for-Optimal-CMOS-Layout/blob/master/Figs/f1.png)

Then you will see a reminder and just click “yes” and you will enter the layout window. Just click “click me” to get an autoLayout shown in the following.

![](https://github.com/ZhenshenQiu/Greedy-Routing-for-Optimal-CMOS-Layout/blob/master/Figs/f2.png)

#Comparison with Cadence Virtuoso
For most of the case, my solution is as optimal as the result of the Cadence Virtuoso. 
For some cases, e.g, **OUT = ~((D*(((((F+G)*(I+J))+(K*L*M))*H)+(N*O))*E)+(A*B*C))**, my solution has 2 more tracks than that of Cadence Virtuoso.

##My Solution
![](https://github.com/ZhenshenQiu/Greedy-Routing-for-Optimal-CMOS-Layout/blob/master/Figs/f20.png)

##Cadence Virtuoso's Solution
![](https://github.com/ZhenshenQiu/Greedy-Routing-for-Optimal-CMOS-Layout/blob/master/Figs/f21.png)

##How to improve
In my case, the routing is actually already optimal. The only difference between the two solutions is the way to go thought the Eular path. While the amount of the diffusion gaps is the same, different polysilicon sequence can make a difference for the number of tracks needed for routing.

One straight forward way to get optimal solution is try all the Eular path and select the best routing result.
