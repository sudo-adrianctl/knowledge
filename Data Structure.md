## Hash Map
hash map is data structure that store information in key-value pairs.

### time complexity
- Insertion: O(1) average / O(n) worst-case.
- Lookup: O(1) average / O(n) worst-case.
- Deletion: O(1) average / O(n) worst-case.
## critical issues
1. Hash collisions
		The hash map store all data in one slot or bucket because The hash function is neither efficient nor secure. 
2. Silent overhead
		when our capacity is full and we need more space we need more space. we need to increase th size of our array. 
		when the array size changes, we need to run the hash function again for every key for every key to find its new position in the expanded array.
		this is big problem for every large hash maps.
3. Thread Safety and Infinite Loops
		If two separate threads attempt to write to or resize the map at the exact same moment, the internal pointers can become permanently corrupted. (This happen in the must of language programming )


Poorly implemented custom keys
	We need to be careful when using mutable objects as keys in a HashMap. If the object's state changes and its hash code changes as a result, the key may no longer be retrievable from the HashMap, while the original entry remains there, potentially causing a memory leak.

---