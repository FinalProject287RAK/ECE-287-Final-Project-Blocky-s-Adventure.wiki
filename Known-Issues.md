# Known Issues

## Known Issues
1. Player will sometimes fall through platforms other than the ones designed this way. One cause of this is that the true VGA drawings on the screen have different dimensions than the dimensions given to them within the code. This lack of accuracy makes it appear as if the block sits within the platform instead of on top of it. Another cause of this is that blocks move at 5 pixels per clock cycle. This was not originally kept in mind when placing the platforms in the stages, so the block will sometimes stop in the platform instead of on top of it.
2. 
## Future Improvements/Fixing Known issues
1. A possible solution to the platform problem would be to move the block at 1 pixel per clock cycle and increase the frequency of the clock used.
2. Refining graphics using matrices to draw sprites. This was not done due to the compile time necessary to process the matrices.
3. Adding ps2 input/keyboard controls. This was attempted, but game design and implementation took precedence over this in the end.
4. Using separate files and components instead of an abundance of processes and signals, as a way to clean up and make the code easier to read.
