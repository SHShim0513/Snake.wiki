# ** Welcome to the Snake wiki!**

##  1. Algorithm
### 1. Shortest Path - BFS
BFS(Breadth First Search) is shortest path search algorithm.<br>
It is a width-first search algorithm using a queue. <br>
This algorithm returns the shortest path through which Snake moves from the start point to the end point.<br>
The shortest path is found by visiting the start node first and then searching all the nodes adjacent to the start node.(In other words, search nodes first in the same level in the tree or graph)<br>

**Step 1** : Visit start node and insert into queue<br>
**Step 2** : Delete the node at the front of the queue until the queue is empty or visits the end point (The node removed from the queue is the parent node of the nodes to be inserted into the queue)<br>
**Step 3** : Insert all nodes into a node queue adjacent<br>
**Step 4** : Determine the parent node of each node<br>
**Step 5** : From the destination node to the start node, parent nodes are looked upside down and the shortest path is found
### 2. Longest Path
### 3. Graph Based Search
This algorithm of main goal is add next direction to snake instance. 

**Step 1** : Search min path from current virtual snake position to Food <br>
**Step 2** : Move virtual snake to searched path and when the virtual snake' body is full in the map, set the first searched direction to real snake <br>
**Step 3** : not step2(when the virtual snake' body is full in the map), search max path from virtual snake's head to virtual snake's Tail. <br><br>If path is exist, return the first direction to real snake<br>
**Step 4** : not step 3(path is exist), search max path from real snake's head to real snake's tail <br>
**Step 5** : not step 4(path is exist), search the max path from current to Food position and set direction the first path <br>
* Caution!! step 3's virtual snake and step 4's real snake's position is different, because when step 2, virtual snake is moved. <br>
### 4. Hamiltonian cycle
## 2. Install
## 3. Excution Methods
## 4. Flow Chart
## 5. Updated Information
* Remove duplication code
* Create menu GUI
* Modify direction key
* Add Annomation(comments) to code
## 6. License
