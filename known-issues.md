#*known issues*


*__issue:__*

>*I'm trying to reintroduce an animation, but once I've run the animation the first time, the second time it does* 

>*not work.*


*__answer:__*
use a libary(in this example,mootools) Inside the script to fire the event: 
`setTimeout(function() {$('/*element's ID that had the animations*/').erase('class')},/*event animation(s total) duratation in miliseconds go here*/)`


*__issue:__*
>*pulse moves non-width defined div elements off the page*

*__answer:__*
use this css: `display: inline-block`

