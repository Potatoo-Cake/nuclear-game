# Gameplay stuff goes here

mostly just notes right now  
will need to sort this into a comprehensible document  

---

Turn based:  
each turn settles on the end of day  
(for example turn 1 ends at 12am, then turn 2 starts)  
could set the turn timer to like a few minutes for a rts experience instead  
each day everyone gain 4 ap(action points) by default  
you need to spend ap to do things like building, attacking, or researching  
you can give other people your ap  

note: the match does not care if someone is offline or absent, they still gain ap  

---

actions:  
every player can spend ap to perform certain actions like building, attacking, defending, etc  
all actions throughout the day is then played simultaneously at the end of the day  
some actions have priority over other actions like:  
intercepting > most unlisted actions > donation(giving ap/moneh/tech) > missile impact  

actions you can do:  
**build**: when selecting an empty map tile, you get the option to build  
**upgrade**: upgrades a building, available when selecting an upgradable building
**research**: when research buildings are available, and a research is available, you can spend ap for research points  
**defending**: launch interceptors against threats (insert detail here)  
**attacking**: launch missiles against other players, ap cost depends on launcher, missile, or payload
**player interaction**: for example, giving ap to other players(which they receive on the next turn), or giving money to other players(1 ap to preform, removes the money gain the next day and give to the receiving player)  
**other interactions**: demolishing, moving, or special building actions, and any unspecified actions

---

nation:  
each player have a 5x5(default) grid map, the center is always occupied by the headquarter  
each grid can have 1 building each  
[more about buildings](buildings.md)  
and for now, every player can have 1 profile in each server, and a match usually is contained within the server (cross-server matches eventually??)  
a match can have up to the whole server as players  

---

hq:  
normal mode: damaged hq give less ap each turn  
hard mode: hq destroyed = eliminated (less ap from damages still applies)  
at base level, hq holds up to 6 ap and generates 4 ap/d  
[more about hq](buildings.md#headquarters)

---

detection:
missiles, planes usually have a stealth efficiency(SE), usually lower than 1  
radars/scanners usually have a detection efficiency(DE)  
having no radar = 0% DE  

detection rate(DR) formula uses: (distance is turns(days) till impact/arrival)  
`DR = SE * (0.5 ^ (distance-1) ) * DETotal`  
`DETotal = (DE * (0.5 ^ (nth-of-radar - 1) ) ) + ...`  

DR means the chance for detection of that day  
Each additional radar only give 50% of their DE, the debuff stacks so, first radar have 100%, second have 50%, third 25%, fourth 12.5%...  
The best radar is calculated first  
Example: (SE = 10%, dist = 2, DE1 = 220%, DE2 = 100%)  
```
0.1 * (0.5 ^ 1) * ( (2.2 * (0.5 ^ 0) ) + (1.0 * (0.5 ^ 1) ) )
= 0.1 * 0.5 * 2.7 = 0.135
DR = 13.5%
```
the missile have a 13.5% chance to be detected that day

Example 2: (SE = 80%, dist = 1, DE = 150%)  

```
0.8 * (0.5 ^ 0) * (1.5 * (0.5 ^ 0) )
= 0.8 * 1 * 1.5 = 1.2
DR = 120%
```

the missile is guaranteed to be detected that day  

---

interception:  
2 ways of intercepting incoming threats, interceptor(SAM) and point defense(AAA)  
SAMs target threats way beyond what AAA can reach, their range is depending on what interceptor used, however, costs interceptors and ap to defend  
AAA can only act on the same turn the threats impact, pretty much as the last line of defense, but they don't cost ap to defend  

same as detection, missiles/threats also have a intercept modifier(IM)(find this a better name, ideally something like xxx efficiency so i can name it "?E")  
both SAM and AAA also have a intercept efficiency (IE)  
however IE of SAM and AAA works differently  

SAM:  
SAM calculates each interceptor vs target independently  
IC is the interception chance, calculated at the turn of hit  

formula:  
`IC = DR * IM * IE`  

Example: (DR = 80%, IM = 75%, IE = 160%)  
```
0.8 * 0.75 * 1.6 = 0.96
```  
the missile have a 96% chance to be intercepted by the interceptor  

Example 2: (DR = 105%, IM = 50%, IE = 100%)  
```
1.05 * 0.5 * 1.0 = 0.525
``` 
the missile have a 52.5% chance to be intercepted by the interceptor  

Example 3: (DR = 480%, IM = 5%, IE = 240%)  
```
4.8 * 0.05 * 2.4 = 0.576
```
the missile have a 57.6% chance to be intercepted by the interceptor  

AAA:  
AAA triggers on the impact turn, in a nutshell, only at 0 distance to impact, all AAA on your map contribute together to intercept missiles  
IC is the intercept chance

first the list of imcoming missiles are sorted in a weighted random, weighted by their speed stat, then each one runs this formula: (choose one formula to use)  
formula 1: `IC = DR * IM * (IETotal / remaining incoming missile)`  
formula 2: `IC = DR * IM * (IETotal / total incoming missile)`  
IETotal is the total of every available AAAs' IE combined  

Example: (DR = 120%, IM = 70%, IETotal = 360%, missiles = 6)  
```
1.2 * 0.7 * (3.6 / 6) = 0.504
```
50.4% to intercept each missile  
