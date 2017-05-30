# ** Welcome to the Snake wiki!**

##  1. Algorithm
### 1. Shortest Path - BFS
### 2. Longest Path
### 3. Graph Based Search
This algorithm of main goal is add next direction to snake instance. 

Step 1 : search min path from current virtual snake position to Food <br>
Step 2 : move virtual snake to searched path and when the virtual snake' body is full in the map, set the first searched direction to real snake <br>
Step 3 : not step2(when the virtual snake' body is full in the map), search max path from virtual snake's head to virtual snake's Tail. <br><br>If path is exist, return the first direction to real snake<br>
Step 4 : not step 3(path is exist), search max path from real snake's head to real snake's tail <br>
Step 5 : not step 4(path is exist), search the max path from current to Food position and set direction the first path <br>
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
