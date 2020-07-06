Why does _molecool_ exist?  To my mind, it serves a multitude of purposes.  Let us begin by summarizing the typical lifetime of simulation code in an experimental physics research group:

1.  A problem is identified for which simulations can provide additional insight or predictive power.
2.  You, a physicist, are given the job of writing some code, which may be based on another person's code or need to be written from scratch.
3.  Being a scientist, and not a programmer, you choose a programming language that you know and love, probably _Mathematica_ or _Python_, but also maybe _Matlab_.  Version control is not considered a priority and something that can be integrated later if desired.
4.  Code is written or bungled together so that results appear to be physically reasonable.  The fact that the code is painfully slow is a mild inconvenience.  Being a quick and dirty programming job, the program structure is likely far from ideal and difficult to debug or benchmark.
5.  Plots are generated for a paper or grant application.
6.  The code either rots on some backup hard drive in a drawer somewhere or in some cases is passed to somebody else via email.  In the latter case, different copies quickly diverge into highly individualized versions.  Some of the versions have bugs, others don't.  Nobody knows who has the best or more recent version.
7.  Future users of the code (in the best case where people will actually use your code) try to extend it to simulated millions of particles or some other unforeseen use case.  Everyone despairs, it just isn't possible because the whole thing is too slow and too memory intensive. 

With the above timeline in mind, it is informative to understand the pitfalls with the above code life cycle.  

I don't think the above experience is a rare exception or edge case, I think it is the norm in experimental science (or at least in physics, I expect other fields are even worse).  Something should be done.    

Here is where a simulation engine comes in.  

## Design goals
1.  The code should be fast.  I mean really fast.  You don't know what it will be used for in the future but if it is slow to begin with, there is no hope for the future.  It should be fast on a laptop, desktop, or a cluster.  It should use parallel processing where applicable.  Are four cores available?  Use them all.  1000?  Use them all.  You get the idea.
2.  The code should support multiple platforms.  Not everyone uses Windows.
3.  The code should use proper version control (meaning _git_) so that multiple people can collaborate on development, and the history is both secure and well documented.  There is a single source of truth, even if that source is distributed.
4.  The code should be easy to use.  Scientists don't want to learn assembly or even (sadly) C.  Typical usage should be done with a scripting language or perhaps even a (gasp!) graphical user interface.
5.  Simple things should be simple.
6.  Hard things should be possible.



