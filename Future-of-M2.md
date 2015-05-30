## Final Session for Macaulay 2 Workshop: Boise 2015

Idea behind Macaulay 2: Providing good infrastructure for mathematicians to perform their own research, and we want to make sure that what you really WANT is there.

> Question: What do YOU want to see in future Macaulay?

Originally, M2 was "What do Dan and Mike want to calculate?" Now it's a little more than that. Keep writing packages, keep contributing.

> Request: Can (and will?) Macaulay2 start implementing parallel processing?

There IS some of this, at a very low level, but the garbage collection in Macaulay2 has been the limiting factor. Things need to be separated enough in the engine so that you can run multiple Grobner bases in the engine and they don't conflict with each other, but going into garbage-collection and fixing that has been the problem. If anyone has ideas of how to fix this (and is good at this type of problem), we would love some help.

Alternately, consider breaking up your problem into multiple pieces (for example, if you are running many different examples) and running them on different computers/copies of Macaulay2. However, if your computation is one BIG computation, there is an experimental package for Grobner bases. There is also a compiled executable called "mgb" that is (probably?) distributed with Macaulay2 that works over finite fields, performing GB bases with modified Fougere algorithm (linear algebra-y.)