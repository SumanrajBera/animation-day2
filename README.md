# Animation - day 2
- Duration 
- Easing

## Duration - Time taken for animation to complete
- Duration is inversely proportion to speed.
- Why its important? Because naturally everything doesn't take same time to move rather there are various factors but what we can use to our advantage for that effect is duration.

## Easing - This adds feeling to the animation
- We can add this with the property called ease.
- Then we can add the family with 3 options (in, out and inOut)
```
in: Animation takes time to start
out: Animation takes time to end
inOut: Animation starts slow and ends slow.
```
- Families
```
none: No easing its same throughout
power
back
bounce
elastic
expo
circ
etc.
```

## How to repeat our animations?
- We make use of repeat property. Always runs n + 1 where n is the number of times mentioned and 1 is initial play
```
Positive number: Defines times you want to run
-1: To run infinitely
```
- We can use make use of yoyo property which is set to true so that it moves naturally rather repeating from start

## Callback methods
- OnStart: This method runs when animation starts and it considers the delay.
- OnComplete: This method runs when animation completes running
- OnUpdate: This method runs when animation updates.