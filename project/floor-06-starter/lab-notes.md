1. A transcript of the demo above (with your own hero name).



=== THE HALL OF ECHOES ===



**What is your name, adventurer? Ben**



**Welcome, Ben.**

**Cantor Resh stands at the lectern at the centre of the hall, eyes half-closed.**

**He repeats whatever you say last. Speak carefully; the hall remembers in stacks.**



**(commands:**

&#x20;  **search <name>                 ΓÇö look up by name in bestiary, inventory, OR event log**

&#x20;  **list                          ΓÇö list the bestiary**

&#x20;  **inventory                     ΓÇö list your inventory**

&#x20;  **inspect <n>                   ΓÇö show the nth item in your inventory**

&#x20;  **take <name>                   ΓÇö add a small item by that name to your inventory**

&#x20;  **sort inventory by <key> \[asc|desc]**

&#x20;                                **ΓÇö key is name, weight, or value**

&#x20;  **undo                          ΓÇö reverse the most recent mutating command**

&#x20;  **lint <text>                   ΓÇö check that brackets/parens/braces in <text> balance**

&#x20;  **log \[n]                       ΓÇö show the last n events, newest first**

&#x20;  **log --oldest \[n]              ΓÇö show the first n events, oldest first**

&#x20;  **clone hero                    ΓÇö deep-copy the hero, print both logs, let the copy die**

&#x20;  **selftest chain                ΓÇö Chain<T> leak + deep-copy harness**

&#x20;  **selftest iterator             ΓÇö Chain<T>::iterator harness**

&#x20;  **selftest stack                ΓÇö Stack<T> push/pop/top/LIFO harness**

&#x20;  **benchmark \[N]                 ΓÇö race the search algorithms**

&#x20;  **benchmark sort \[N] \[--sorted] \[--bad-pivot]**

&#x20;                                **ΓÇö race the sorting algorithms**

&#x20;  **benchmark log \[N]             ΓÇö race Chain::push\_front vs vector insert(begin)**

&#x20;  **battle warden                 ΓÇö face the Warden of the Foundations**

&#x20;  **help                          ΓÇö this screen**

&#x20;  **quit                          ΓÇö leave the dungeon)**



**> selftest stack**

&#x20; **empty Stack<int>: size==0 \&\& empty(): OK**

&#x20; **push(7): size==1 \&\& top()==7: OK**

&#x20; **push 1,2,3: size==3 \&\& top()==3 (LIFO): OK**

&#x20; **after pop(): size==2 \&\& top()==2: OK**

&#x20; **drain to empty: size==0 \&\& empty(): OK**

&#x20; **all phases OK**

**> lint ({a} (b) \[c])**

&#x20; **balanced**

**> lint ({)}**

&#x20; **not balanced**

**> lint hello (world**

&#x20; **not balanced**

**> inventory**

&#x20;  **1.  Rusty sword       (wt 4.0, val 5)**

&#x20;  **2.  Healing potion    (wt 0.5, val 12)**

&#x20;  **3.  Iron key          (wt 0.1, val 0)**

&#x20;  **4.  Loaf of bread     (wt 0.1, val 1)**

&#x20;  **5.  Cloak of shadows  (wt 1.5, val 80)**

**> take Lantern**

&#x20; **Taken: Lantern  (wt 0.1, val 1)**

**> sort inventory by weight**

&#x20;  **1.  Iron key          (wt 0.1, val 0)**

&#x20;  **2.  Loaf of bread     (wt 0.1, val 1)**

&#x20;  **3.  Lantern           (wt 0.1, val 1)**

&#x20;  **4.  Healing potion    (wt 0.5, val 12)**

&#x20;  **5.  Cloak of shadows  (wt 1.5, val 80)**

&#x20;  **6.  Rusty sword       (wt 4.0, val 5)**

**> undo**

**Undid: sort inventory by weight**

**> inventory**

&#x20;  **1.  Rusty sword       (wt 4.0, val 5)**

&#x20;  **2.  Healing potion    (wt 0.5, val 12)**

&#x20;  **3.  Iron key          (wt 0.1, val 0)**

&#x20;  **4.  Loaf of bread     (wt 0.1, val 1)**

&#x20;  **5.  Cloak of shadows  (wt 1.5, val 80)**

&#x20;  **6.  Lantern           (wt 0.1, val 1)**

**> undo**

**Undid: take Lantern**

**> inventory**

&#x20;  **1.  Rusty sword       (wt 4.0, val 5)**

&#x20;  **2.  Healing potion    (wt 0.5, val 12)**

&#x20;  **3.  Iron key          (wt 0.1, val 0)**

&#x20;  **4.  Loaf of bread     (wt 0.1, val 1)**

&#x20;  **5.  Cloak of shadows  (wt 1.5, val 80)**

**> undo**

**Nothing to undo.**

**> quit**

**The cantor falls silent. The last echo decays. The hall is quiet.**



2\. The ADT-vs-DS one-pager. In two short paragraphs: define abstract data type and data structure in your own words, then state which one Stack is and which one Chain is. End with one sentence on why Stack<T> as an adapter over Chain<T> reinforces the distinction.



**The abstract data type serves more as a the rules and regulations of how we control data flow while data structures are the actual entities that data interacts with. The best way I can think of it is like the ways you could enter a building. If people represent data then the building itself serves as the data structure. You might want to control how people go into the house (like through the backdoor or garage), so you modify the locks of the house. Maybe only some doors allow entry and others are designated for exiting. The way you dictate how people can enter the building would be an example of an ADT.** 



**In our Lab the Stack<T> is an ADT while the Chain<T> is the data structure. The Stack<T> is dictating the flow of how nodes are created and returned from the Chain<T>. It follows LIFO convention by having entries added at the head of the chain and also removed from the head of the chain. If you have multiple orders added to a system following this convention then the one added last is also the one returned first. Stack<T> being an adapter over Chain<T> reinforces the distinction between ADT and data structures because it displays that the ADT is more concerned with how the data enters the structure underneath rather the actual architecture.** 



3\. The cheap swap. In hero/Stack.h, swap the storage underneath your stack from Chain<T> to std::vector<T>. Six small edits, all in that one file: #include "Chain.h" → #include <vector>; Chain<T> chain\_; → std::vector<T> chain\_;; push\_front → push\_back; pop\_front → pop\_back; and head()->data → back() in both top() overloads. Leave size() and empty() alone. Build, run selftest stack, and paste the output. Then run benchmark log 1000 (the Floor 4 prepend bench — give it the 1000; without a number it runs a sweep that takes many minutes in a Debug build). Paste that too. Does the benchmark change? Why or why not? (Hint: open hero/ChainBench.cpp and look for the word Stack.) Restore Stack.h when you’re done.

> selftest stack
  empty Stack<int>: size==0 && empty(): OK
  push(7): size==1 && top()==7: OK
  push 1,2,3: size==3 && top()==3 (LIFO): OK
  after pop(): size==2 && top()==2: OK
  drain to empty: size==0 && empty(): OK
  all phases OK

 benchmark log 1000
  N=   1000   Chain::push_front =     4.35 ms   Bag::insert(begin) =    67.40 ms

The benchmark doesn't change because the chain was originally a wrapper we made over a vector.

4\. An empty stack call. Paste this block at the very top of main() in main.cpp, right after int main() {:



{   // LAB 6 ITEM 4 -- temporary

&#x20;   Stack<int> s;

&#x20;   std::cout << "about to call top() on an empty stack...\\n";

&#x20;   std::cout << "top() = " << s.top() << "\\n";

&#x20;   std::cout << "survived\\n";

}


Build and run. Paste what you see — the console text, the exit code Visual Studio prints, or the debugger’s message. Then guard it: replace the top() line with if (!s.empty()) std::cout << "top() = " << s.top() << "\\n"; else std::cout << "stack is empty\\n"; and run again. In one sentence: what does the stack ADT not promise (a queue, a list, and a map don’t promise it either), and what should callers always do? Delete the block when you’re done.

Exception thrown: read access violation.
dungeon::Stack<int>::top(...) returned nullptr.

These ADTs do not promise that they have anything populating them. You need a base case when accessing them for if they are empty otherwise you will be accessing a nullptr. 


5\. One recursive function, one stack. Here is Floor 1’s recursive binary search (from bestiary/Search.cpp), rewritten to search a std::vector<int>. Paste it into main.cpp above int main(), along with a Range struct:



int binSearchRec(const std::vector<int>\& v, int target, int lo, int hi) {

&#x20;   if (lo >= hi) return -1;

&#x20;   int mid = lo + (hi - lo) / 2;

&#x20;   if (v\[mid] == target) return mid;

&#x20;   if (v\[mid] <  target) return binSearchRec(v, target, mid + 1, hi);

&#x20;   return                       binSearchRec(v, target, lo,      mid);

}



struct Range { int lo, hi; };

Now write int binSearchStack(const std::vector<int>\& v, int target) right below it — the same algorithm, with no recursion, using a Stack<Range>. The shape: push the starting range {0, (int)v.size()}; then, while the stack isn’t empty, read the top(), pop() it, and do what one recursive call would have done — except where the recursive version calls itself, you push the new range instead. Test both at the top of main():



{   // LAB 6 ITEM 5 -- temporary

&#x20;   std::vector<int> v = {2, 5, 8, 13, 21, 34, 55};

&#x20;   for (int t : {2, 13, 55, 4, 99}) {

&#x20;       std::cout << t << ": recursive=" << binSearchRec(v, t, 0, (int)v.size())

&#x20;                 << "  stack=" << binSearchStack(v, t) << "\\n";

&#x20;   }

}

Paste your binSearchStack and the output (both columns should match). In two sentences: what does the explicit-stack version show that the recursive one hides? (Bonus: what is the most Ranges your stack ever holds at once, and why?) Delete the temporary code when you’re done.

int binSearchStack(const std::vector<int>& v, int target) {
    Stack<Range> x;
    x.push({ 0, (int)v.size() });
    while (!x.empty()) {
        Range temp = x.top();
        x.pop();
        int mid = temp.lo + (temp.hi - temp.lo) / 2;
        if (v[mid] == target) return mid;
        if (v[mid] < target) x.push({ mid + 1, temp.hi });
        else x.push({ temp.lo, mid });
    }
    return -1;
}

My attempt had me enter an infinite loop at index 1 on the number four that didn't exist but for some reason I didn't crash. I think I either didn't have a good exit clause or I wasn't properly updating how it needed to push the values. The other choices before it worked, but maybe because I built it wrong I wasn't able to discern what the recursive one should have hid. 

2: recursive=0  stack=0
13: recursive=3  stack=3
55: recursive=6  stack=6
4: recursive=-1  stack=

This was the first attempt. I was curious so I tried removing the 4 from the test cases to see what would happen. That one actually crashed on me so I know I entered some form of loop. 

6\. One-paragraph reflection. You wrote four one-line methods this week (top() came written). What did you spend the rest of class time on, and why was that the right ratio? Compare to Floor 4, when you wrote a destructor, a copy ctor, an operator=, and a Rule-of-Three discussion in roughly the same amount of class time.

We only spent the first day working on those method for our stack while the rest of the time was spent creating an isBalanced test, and finally an undo call. The reason why we were able to spend so little time on the methods for our Stack was because we had already built the foundations with our chain in the previous labs. In the same way the chain was a wrapper over a vector, our Stack was built on top of those chains. The main difference was that we applied some restrictions on what ways they could be accessed. A stack is an ADT bound by the idea of LIFO, and while it didn't have to specifically need to use the same methods we did it needed to follow the same concepts. 
