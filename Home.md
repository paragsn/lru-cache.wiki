Welcome to the lru-cache wiki!
  
# **Implementation**
  
## **What is LRU Cache ?**
  
LRU cache is cache replacement strategy by which the least recently used items are discarded first  
  
## **Disk Backed ?**  
  
There are two levels of Cache  
1. Memory - fast but less amount of space w.r.t Disk  
2. Disk - Less Fast than memory but more amount of space w.r.t Memory  
  
## **Data Structures Used**  
  
1. **HashMap**:  
Hash Map  
  
2. **ConcurrentLinkedQueue**:   
Unbounded Thread safe queue  
This queue orders elements in FIFO (First-in-first-out) manner

3. **LinkedBlockingQueue**:  
Producer Consumer mechanism Queue
  
## **Thread Safety**  
  
We have used ReentrantLock for locking  
  
## **Algorithm**  
  
We have used three data structures to implement the LRU Cache.  
  
* Queue is implemented using a ConcurrentLinkedQueue. As the ConcurrentLinkedQueue is unbounded the maximum size of the queue will be equal to the total number of Pages in the cache. The most recently used Pages will be near the tail end and least recently Pages will be near the head end.  
  
* A HashMap with Page number(reference) as key and value as contents of the Page.  
  
* We keep track of Page usage from map by ordering the key entries in the queue  
  
* This is disk backed, when Hashmap reaches its maximum memory then the entries which are least recently used are removed from memory and inserted in disk  
  
* While getting value from cache, first check if value for a key is present in memory if not then check if present on disk  
   
### **Operations**  
  
1. **PUT()** - Put a page in cache:  
  
* Check first if the size of the map has exceeded the max size permitted   
* If yes then   
   * Remove the Element from the head of the queue  
   * Remove the Entry for that key from Map as well  
   * Add Entry to Disk Cache
  Do this until the size of the map is under max size  
  
* Now check if the key was already present in the map  
* If yes then  
    * Put The new Key and value in Map which will override the previous entry  
    * Put key to blockingQueue (Independent thread monitors this blocking queue will remove key from queue and add it to the tail)  
* If no then  
    * Put The new key and value in Map and add the key to the tail of queue  
  
2. **GET()** - Access a page from Cache  
* Get value from map for the key
    * If value found     
        * Put key in blocking queue (Independent thread monitors this blocking queue will remove key from queue and add it to the tail)          
        * Return the corresponding value for the key from Map
    * If not found then   
    * Search in disk cache  
        * If not found return null        
        * If found then return value also add to the map in memory  
        * Add key to the tail of queue
  

## **Complexities**  
  
**TIME**
  
**GET()**  
  
get value from map - O(1)  
Add Key to blocking queue - O(1)  
get from disk - O(1)  

  
**PUT()**  
  
poll from queue - O(1)  
put entry in map - O(1)  
Add Key to blocking queue - O(1)    
Put entry to disk - O(1)  
  
When size exceeds max size  
remove entry from map - O(1)
add entry to disk - O(1)     
  
  
Overall Time Complexity of GET - O(1)  
  
Overall Time Complexity of PUT  
If key not present - O(1)  
If key already present - O(1)    
  
**SPACE**  
  
Memory: Queue + HashMap + BlockingQueue - O(n)  
Disk: O(n)

Overall Space Complexity of cache - O(n)  
