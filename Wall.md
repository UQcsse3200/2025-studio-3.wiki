# About
At the back of the level, there is a wall that gets constructed at the start of every level. Technically it counts as one of your defences. The wall has `100` health and deals `1000` damage upon being broken. This 'death damage' is applied to enemies whose hitboxes are on the same tile as the wall. In the next two tiles over, any enemies on those tiles get knocked back. That is, suppose the wall exists on tile `(0, 3)`, so on the third lane. Then robots on `(0, 3)` die instantly when it breaks. Robots on `(1, 3)` get pushed back to `(4, 3)` and robots on `(2, 3)` get pushed back to `(5, 3)`. This was done in an attempt to balance the early game, and also to make the wall a unique type of last resort in the case that you are losing - You can try to group up a bunch of robots with a shield unit, then let them hit the wall. Strategy at its finest!

Below is a visual representation of the areas affected by the wall's death and what those effects are
<img width="1344" height="543" alt="wall-example" src="https://github.com/user-attachments/assets/be179fd3-53fd-4bb1-8ebc-db4ae2e5371c" />


# Creation

