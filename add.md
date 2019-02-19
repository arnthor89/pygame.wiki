## Description

The add function is a part of the Sprite class, and it is responsible for adding sprites or a sequence of sprite to a group of sprites. There are several add functions that can be used, but this particular one is used when handling layers - for each scene there might exist several "screen layers". If the passed sprite contains a layer attribute, that layer will be used. If the argument **kwargs contains a layer, the sprite/sprites will use that layer (overwriting the sprites layer attribute if it exists). If no layer is passed, then the default layer will be used. 

## Complexity

The cyclomatic complexity of this function is 11, nloc is 47 so it's not very long.

## Refactoring Strategy

Adding one sprite to a group and adding layer attributes internally for that sprite should be trivial, I think some complexity is introduced when handling a sequence of sprites. One idea for refactoring would be to split the add method to one that handles the addition of a single sprite to a group, and one that sorts out single sprites from a sequence of sprites (and sending the single sprite to the add function).