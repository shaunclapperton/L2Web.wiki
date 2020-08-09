Quiz bug

When i renamed my quiz page from contact.html to quiz.html i didnt change the setTimeout function so it was refrshing to page name contact.html. It took me a while to figure out why this was happening and i looked through my code a couple times. I eventualy found the problem and fixed the bug by changing the function from 
**setTimeout(//resets the page after 3 seconds to ask the user another question.**
        **function(){window.location.href='contact.html';}**
        **,2500);**
to 

**setTimeout(//resets the page after 3 seconds to ask the user another question.**
        **function(){window.location.href='quiz.html';}**
        **,2500);**