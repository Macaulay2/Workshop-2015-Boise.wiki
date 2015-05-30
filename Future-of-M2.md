## Final Session for Macaulay 2 Workshop: Boise 2015

Idea behind Macaulay 2: Providing good infrastructure for mathematicians to perform their own research, and we want to make sure that what you really WANT is there.

> Question: What do YOU want to see in future Macaulay?

Originally, M2 was "What do Dan and Mike want to calculate?" Now it's a little more than that. Keep writing packages, keep contributing.

> Request: Can (and will?) Macaulay2 start implementing parallel processing?

There IS some of this, at a very low level, but the garbage collection in Macaulay2 has been the limiting factor. Things need to be separated enough in the engine so that you can run multiple Grobner bases in the engine and they don't conflict with each other, but going into garbage-collection and fixing that has been the problem. If anyone has ideas of how to fix this (and is good at this type of problem), we would love some help.

Alternately, consider breaking up your problem into multiple pieces (for example, if you are running many different examples) and running them on different computers/copies of Macaulay2. However, if your computation is one BIG computation, there is an experimental package for Grobner bases. There is also a compiled executable called "mgb" that is (probably?) distributed with Macaulay2 that works over finite fields, performing GB bases with modified Fougere algorithm (linear algebra-y.)

> Question: What is garbage collection?

When you're done running a calculation in Macaulay2, the memory/data you used during the computation doesn't automatically go away. That's what garbage collection does -- clears out old processes that you're done using. With many threads going simultaneously and lots of memory usage though sometimes this fails.

Also, consider looking for machines with more RAM directly (perhaps check with colleagues at your University/College.)

> Question: Is there any interface between Macaulay and C++? Or any other scientific language?

Short answer is no, not without recompiling the system. Even with recompiling, it takes a little bit of effort. If you have a program you want to connect to, you can use a textual interface. (There are several M2 packages that call other programs for calculations and recover results, for reference, e.g. gfan, 4ti2, normalize, GAP, Nauty. There are (undistributed) things to send data to Magma and Singular too.)

> Question: Is there a reason ZZ/n isn't implemented for n composite?

Short answer again: Nobody has really asked for them, but we could add there. There IS a way to do that

Note also: Finite field sizes have increased since the last distribution! You can go to 2^32 with factorization, and up to 2^64 if you don't need to factor.

    R = ZZ[vars 0]
    R/sub(ideal"6",R)

We also want to improve how fraction fields work in Macaulay2. Some grad students have worked on it, but it hasn't been a particularly good project for them. We also want to improve how Macaulay2 handles noncommutative rings (Frank Moore has done some of this) and local rings.