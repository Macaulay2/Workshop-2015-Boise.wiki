# Notes from Ask Dan and Mike Session on May 29th, 2015

Question session on [Macaulay2](http://www.math.uiuc.edu/Macaulay2/) at Workshop at Boise State University.

> Question 1: "How can I create a list with a LOT of variables, say indexed by a list of ordered pairs"

* Answer: Use a sequence rather than a list to have your variables print out nicely. Ring variables are one of the most tricky parts inside of Macaulay2, so keeping track of them is key.

> Question 2: "How do I code up an algebra structure that includes a multiplication?"

* Answer: You can do that, but it's not well supported (and will be missing, for example, the ability to do matrix multiplication.

> Question 3: "Are there packages that can handle algebras, e.g. DG-algebras?"

* Answer: Yes, and see [Frank Moore's](http://users.wfu.edu/moorewf/) packages on DGalgebras and NGalgebras for more details on how to input type. Mike and Frank are currently working on integrating this multiplication into Macaulay2.

> Question 4: "Is there a limit on how many arguments a method can take?"

* Answer: Yes, you can pass at most four arguments. To add additional optional arguments, use code such as:

---
    foo = method( Options => {Limit=>4} )
    foo(InputType,...,InputType) := Output => opts -> (
    if opts.Limit === 4 then (
    )
    if opts.Limit =!= 4 then (
    )
    )
---

* Remark: If there's something you run into in Macaulay2 that you think is a bug/feature/problem, make an issue of it on GitHub! It's more likely that you'll receive a response/update there than if you just e-mail Mike or Dan and hope they remember. Go to the [Issues](https://github.com/Macaulay2/M2/issues) page on the main Macaulay2 branch on GitHub to add details. Be sure to include your actual code (put it between a pair of markups "---" at the beginning and ending of your code.)

> Question 5: "While Macaulay2 is running, can you change its working directory?"

* Answer: No, not exactly. You can however add a new directory to your path. To see what your path is, type:

---
    path
---

   And to add a new directory to your path, use code:

---
    path = append(path,"/User/YourDirectory/foo")
---


