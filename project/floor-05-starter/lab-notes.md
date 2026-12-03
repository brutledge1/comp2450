1. The transcript. A transcript of the demo above, pasted from your terminal.



> search Goblin

Goblin   HP 8   ATK 2   weakness: fire

&#x20; (found in bestiary)

> search Iron key

&#x20; Iron key  (wt 0.1, val 0)

&#x20; (found in inventory)

> search began

&#x20; began session as "dot"

&#x20; (found in event log)

> log

&#x20;  1.  search began ΓÇö found in event log

&#x20;  2.  search Iron key ΓÇö found in inventory

&#x20;  3.  search Goblin ΓÇö found in bestiary

&#x20;  4.  began session as "dot"

&#x20; (newest first; chain length 4)

> log --oldest 3

&#x20;  1.  began session as "dot"

&#x20;  2.  search Goblin ΓÇö found in bestiary

&#x20;  3.  search Iron key ΓÇö found in inventory

&#x20; (oldest first; chain length 4)

> selftest iterator

&#x20; range-for over Chain<int>: OK

&#x20; std::find(Chain<int>, 42): OK

&#x20; std::distance(begin, end): OK

&#x20; range-for over const Chain<int>\&: OK

&#x20; std::reverse(Chain<int>) ΓÇö first now == 9: OK

&#x20; all phases OK

> quit

The lens dims. The lens does not remember what it saw ΓÇö only how it moved.



2\. Plant the bug. hero/Chain.h has two pre-increment operator++s. You want the one in class iterator, not the one in const\_iterator — log walks a non-const chain, so it never calls the const one. Change its p\_ = p\_->next to p\_ = p\_->prev. Build, run two or three search commands so the chain holds several events, then run log and paste what happens. Run only log: once Friday’s operator-- is written, selftest iterator crashes while this bug is in. Restore.



> search Goblin

Goblin   HP 8   ATK 2   weakness: fire

&#x20; (found in bestiary)

> search Iron key

&#x20; Iron key  (wt 0.1, val 0)

&#x20; (found in inventory)

> search began

No such creature, item, or past event under that name.

> search Wraith

Wraith   HP 14   ATK 4   weakness: holy

&#x20; (found in bestiary)

> log

&#x20;  1.  search Wraith ΓÇö found in bestiary

&#x20; (newest first; chain length 5)





3\. Skip end(). Change the non-const end() — the one that returns iterator — to return an iterator wrapping head\_ instead of nullptr. Build, run a couple of search commands, then walk the non-empty chain two ways: log walks it from begin() to end(), and phase 1 of selftest iterator is a range-based for over a 100-element chain. Paste what both print. (The selftest’s FAIL messages were written for Monday’s stubs, so they will blame operators you did not touch. The cause is your end().) Restore. In one sentence — what invariant of the iterator contract did the broken end() violate?



> search Goblin

Goblin   HP 8   ATK 2   weakness: fire

&#x20; (found in bestiary)

> search Iron key

&#x20; Iron key  (wt 0.1, val 0)

&#x20; (found in inventory)

> search Wraith

Wraith   HP 14   ATK 4   weakness: holy

&#x20; (found in bestiary)

> search began

No such creature, item, or past event under that name.

> log

&#x20; (the chain is empty ΓÇö nothing to remember yet)

> selftest iterator

&#x20; range-for over Chain<int>: FAIL ΓÇö begin == end (stub returns true) ΓÇö implement operator++ and operator==



End should point one past the last element and have the value of nullptr, so because it is null terminated it can't recognize that it is at the end. 



4\. The std::sort error. In main.cpp, find the line near the top of main() that pushes "began session as …" onto hero.eventLog. Directly below it, add this line:



std::sort(hero.eventLog.begin(), hero.eventLog.end());



Build — it fails. Paste the full compiler error. Find and quote the line that names an iterator category requirement. Visual Studio never writes “random access” in words: the category shows up only as the name of std::sort’s template parameter, \_RanIt, in the see reference to function template instantiation notes (g++ spells it \_RandomAccessIterator). Then, in one sentence: which operation is the standard library asking for that your iterator doesn’t provide? Delete the line.



binary '-': 'const \_InIt' does not define this operator or a conversion to a type acceptable to the predefined operator

and

'std::\_Sort\_unchecked': no matching overloaded function found



It claims that there was no overload function to handle the sorting error. 



5\. auto vs spelled-out types. The starter has no range-based loop over the event log, so write one first. The same spot in main.cpp you used for item 4 is a fine temporary home:



for (const auto\& s : hero.eventLog) std::cout << s << "\\n";

Then write the same walk a second time as an explicit loop whose iterator type is spelled out — Chain<std::string>::const\_iterator — starting at cbegin() and stopping at cend(). Both compile and print the same thing. Paste both loops into your notes; they don’t need to stay in main.cpp. In two sentences: which version is easier to maintain when you later change the container type, and why?



for (const auto& s : hero.eventLog) std::cout << s << "\n";
for (Chain<std::string>::const_iterator s = hero.eventLog.cbegin(); s != hero.eventLog.cend(); s++) std::cout << *s << "\n";

The auto is much easier to handle than the named type. You don't have to change anything if you push a different type for the first scenario, but in the second one I wrote it requires me to actively change the type that is being passed to the for loop. 



6\. One-paragraph reflection. You wrote two versions of printLog on Floor 4½ — one walking forward, one walking backward — and they were structurally identical except for three substitutions. (Look back at printLog and printLogOldest in your Floor 4½ hero/Hero.cpp and find the three before you write.) This week they collapsed into one function. State, in your own words, what abstraction the iterator type provides that lets that collapse happen.

By using a template over our iterator we can pass in various forms of iterators like forward and back. The process of traversing it is still the same where it will travel across a range until the end, but the definition of where the iterator starts from can vary without changing the code of the function. 

