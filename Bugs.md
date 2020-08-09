**_Quiz bug_**

When i renamed my quiz page from contact.html to quiz.html i didnt change the setTimeout function so it was refrshing to page name contact.html. It took me a while to figure out why this was happening and i looked through my code a couple times. I eventualy found the problem and fixed the bug by changing the function from 
**setTimeout(//resets the page after 3 seconds to ask the user another question.**
        **function(){window.location.href='contact.html';}**
        **,2500);**
to 

**setTimeout(//resets the page after 3 seconds to ask the user another question.**
        **function(){window.location.href='quiz.html';}**
        **,2500);**

_**Wrong Answer bug**_
I had a bug in my code where the wrong correct answer was showing up for my questions. I looked through my code and eventually realised that i wasnt counting up from 0 in my Java. This created lots of bugs throughout the quiz. I fixed this by changing my code and counting up form 0 rather than 1.

