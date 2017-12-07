# Known Issues

## Known Issues
1. Player will sometimes fall through platforms other than the ones designed this way. One cause of this is that the true VGA drawings on the screen have different dimensions than the dimensions given to them within the code. This lack of accuracy makes it appear as if the block sits within the platform instead of on top of it. Another cause of this is that blocks move at 5 pixels per clock cycle. This was not originally kept in mind when placing the platforms in the stages, so the block will sometimes stop in the platform instead of on top of it. This also causes some of our walls not to be completely solid occasionally.
2. Some of the coins will not disappear when you get in the region specified in the code, requiring the player to jump around the coin in order to collect it.
3. Due to issues with coins being sensed or disappearing, the 7-digit display for scoring doesn't work correctly, often counting too many or no coins at all.
## Future Improvements/Fixing Known issues
1. A possible solution to the platform problem would be to move the block at 1 pixel per clock cycle and increase the frequency of the clock used.
2. Refining graphics using matrices to draw sprites. This was not done due to the compile time necessary to process the matrices.
3. Adding ps2 input/keyboard controls. This was attempted, but game design and implementation took precedence over this in the end.
4. Using separate files and components instead of an abundance of processes and signals, as a way to clean up and make the code easier to read. A clean sweep to get rid of needed variables wouldn't hurt either.
5. Refine the code that detects where the player is in order to delete the coins and simplify how the coins are redrawn as white to show they have been collected. This will also fix the points/scoring 7-digit display system.
