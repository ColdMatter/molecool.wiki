Why does _molecool_ exist?  To my mind, it serves a multitude of purposes.  Let us begin by summarizing the typical lifetime of simulation code in an experimental physics research group:

1.  A problem is identified for which simulations can provide additional insight or predictive power.
2.  You, a physicist, are given the job of writing some code, which may be based on another person's code or need to be written from scratch.
3.  Being a scientist, and not a programmer, you choose a programming language that you know and love, probably _Mathematica_ or _Python_, but also maybe _Matlab_.  Version control is not considered a priority and something that can be integrated later if desired.
4.  Code is written or bungled together so that results appear to be physically reasonable.  The fact that the code is painfully slow is a mild inconvenience.  Being a quick and dirty programming job, the program structure is likely far from ideal and difficult to debug or benchmark.
5.  Plots are generated for a paper or grant application.
6.  The code either rots on some backup hard drive in a drawer somewhere or in some cases is passed to somebody else via email.  In the latter case, different copies quickly diverge into highly individualized versions.  Some of the versions have bugs, others don't.  Nobody knows who has the best or more recent version.
7.  Future users of the code (in the best case where people will actually use your code) try to extend it to simulated millions of particles or some other unforeseen use case.  Everyone despairs, it just isn't possible because the whole thing is too slow and too memory intensive. 

It is informative to understand the pitfalls with the above code life cycle.  The most obvious problem comes in the form of _knowledge transfer_.  With individualized codebases and fragmented version control (if any), passing the code from one person to another is an error-prone and inefficient process.  Bugfixes or new capabilities don't propagate between users.  Co-working or collaboration on a codebase is nearly impossible.  The code itself is fragile and can be lost by the failure of a single hard drive (I've seen this happen as recently as 2020, which seems silly.  Human nature is difficult to design against.).    

I don't think the above experience is a rare exception or edge case, I think it is the norm in experimental science (or at least in physics, I expect other fields are even worse).  Something should be done.  This is where a simulation engine comes in.  


## What is a simulation _engine_?

This one is a little hard to quantify.  Let's take an example of the modern video game industry (disclaimer: the last video game console I owned was a Super Nintendo so I'm hardly a bonefide expert on video games).  In olden days, each video game had it's own code for physics, lighting and visual effects, etc.  Now, individual games are built on top of a game _engine_ that handles all those common features with only the gameplay itself (levels, characters etc.) being built as part of the game.  Use of a backend/kernel engine allows code to be shared between games.  Development and addition of features in the engine benefit not only existing applications/simulations but all future applications built on that engine.    

In practice, an engine is just a static or dynamic library of code that a user/client application (or, in our case, simulation) can leverage to get what they want to get done, well, done.  Many of the implementation details, like how to propagate a particle from one time step to the next or how to generate random numbers, are abstracted away.  The user can focus on the physics, not the coding.  

While I think a simulation engine like _molecool_ will be useful (otherwise, why write it), it must be said that there is the possibility that something is lost along the way.  Writing your own code from scratch is actually a decent way to learn physics.  I just think that, in most circumstances, most researchers spend too much time writing bad code.  I'm certainly guilty of this, _molecool_ is my attempt to atone for my sins.    


## Design goals
1.  The code should be fast.  I mean really fast.  You don't know what it will be used for in the future but if it is slow to begin with, there is no hope for the future.  It should be fast on a laptop, desktop, or a cluster.  It should use parallel processing where applicable.  Are four cores available?  Use them all.  1000?  Use them all.  You get the idea.
2.  The code should support multiple platforms, including clusters.  Not everyone uses Windows.
3.  The code should use proper version control (meaning _git_) so that multiple people can collaborate on development, and the history is both secure and well documented.  There is a single source of truth, even if that source is distributed.
4.  The code should be easy to use.  Scientists don't want to learn assembly or even (sadly) C.  Typical usage should be done with a scripting language or perhaps even a (gasp!) graphical user interface.
5.  Simple things should be easy.
6.  Hard things should be possible.
7.  The code should be structured so that new capabilities can be added over time.
8.  Benchmarking should be easy so that developers can most effectively target their time for optimization.


