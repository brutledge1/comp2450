1. A transcript of the demo above. Paste it from your terminal.

> search Goblin

Goblin   HP 8   ATK 2   weakness: fire

> inventory

&#x20;  1.  Rusty sword       (wt 4.0, val 5)

&#x20;  2.  Healing potion    (wt 0.5, val 12)

&#x20;  3.  Iron key          (wt 0.1, val 0)

&#x20;  4.  Loaf of bread     (wt 0.1, val 1)

&#x20;  5.  Cloak of shadows  (wt 1.5, val 80)

> sort inventory by desc

Unknown sort key. Try: name, weight, or value.

> sort inventory by desc value

Unknown sort key. Try: name, weight, or value.

> sort inventory by value desc

&#x20;  1.  Cloak of shadows  (wt 1.5, val 80)

&#x20;  2.  Healing potion    (wt 0.5, val 12)

&#x20;  3.  Rusty sword       (wt 4.0, val 5)

&#x20;  4.  Loaf of bread     (wt 0.1, val 1)

&#x20;  5.  Iron key          (wt 0.1, val 0)

> inspect 99

No such item. (index 98 out of bounds for size 5)

> log 8

1\. error: index 98 out of bounds for size 5

Newest first; chain length 5

2\. sort inventory by value desc

Newest first; chain length 5

3\. inventory ΓÇö listed 5 items

Newest first; chain length 5

4\. search Goblin ΓÇö found in bestiary

Newest first; chain length 5

5\. began session as "Dot"

Newest first; chain length 5

> benchmark log 10000

&#x20; N=  10000   Chain::push\_front =    31.69 ms   Bag::insert(begin) =  5975.78 ms

> selftest chain

&#x20; Chain<int> allocations:  1000   deallocations:  1000   leaked:     0   OK

> quit

The forge cools. The chain dissolves link by link.



2\. Comment out your destructor body so it does nothing. Run selftest chain again. Paste the output. How many nodes leaked? Restore the destructor and confirm the count returns to zero.



> selftest chain

&#x20; Chain<int> allocations:  1000   deallocations:     0   leaked:  1000   LEAK ΓÇö implement \~Chain() / clear()

All chains were leaked.



3\. Try to copy a chain. Add this two-liner to main.cpp somewhere harmless and try to compile it: Chain<int> a; a.push\_front(1); Chain<int> b = a;. Paste the compiler error. Which line of Chain.h is the compiler pointing at? In one sentence, explain why the compiler refuses — what would go wrong at end-of-program if it had let you?


'dungeon::Chain<int>::Chain(const dungeon::Chain<int> &)': attempting to reference a deleted function
Points to line Chain(const Chain&) = delete;
This stops the sharing of nodes because it would copy the head pointer and would crash if they both went out of scope as they would be deleting the same nodes. 


4\. Time push\_front against insert(begin()). Paste your benchmark log 100000 output. Both inserts do “the same thing” — put the new element at the front. Why does the vector version cost \~1000× more for N = 100,000? Answer in terms of what std::vector::insert(begin()) is physically doing to memory.

> benchmark log 100000
  N= 100000   Chain::push_front =   172.93 ms   Bag::insert(begin) = 697245.56 ms

We can think of vectors as a solid block of memory. If we were to push one instance to the front of the block that means shifting over every value after by 1 which can take a long time depending on the size of your vector. The chain is connected through pointers so all you have to do is link a new node as the head: Nothing needs to be relocated.


5\. One-paragraph reflection. Mavren keeps the bestiary in a Bag<Monster> but the event log in a Chain<std::string>. Defend her choice for each container — what access pattern does each face, and what would go wrong if you swapped them?

When you view an event log you tend to want a sequential list of what happened. The Chain container enables this by having up to two pointers on each node: something that happened before and something that happened after. The Bag ADT doesn't care about the specific order of things. For the bestiary we don't necessarily need the monsters to be kept in a certain order; we just want to know if they are there. They can be sorted after if needed, but it doesn't initially call for them to be kept in a certain order. If you were to try to have the event log in a Bag ADT you would miss out on having the events be naturally ordered by the restrictions of the chains; we also don't want the order of events to be changed after if possible. 