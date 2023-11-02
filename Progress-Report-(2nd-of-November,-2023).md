Currently, the project is in its early stages of basic ideas and code but it seems to be progressing nicely. I am able to fire a projectile by inputting a launch angle and velocity into the backend functions (rather than being able to actually interact with the frontend).

My biggest blunder so far has easily been screwing up how a projectile's x and y coordinates should be tracked after it has been fired (see before and after the "fixed up trajectory path so that it is parabolic" in simulationJS.js). But now that is fixed up so the path of the projectile is actually mathematically valid. 

The upcoming things to implement are:
- Getting the 'Fire!' button to be what causes the projectile to fire (rather than refreshing the page).
- Being able to change the angle via dragging the cannon so that it rotates along its fixed pivot.
- Figuring out what velocity and acceleration value I should be putting into my simulationJS.js file so that it effectively simulates real life. (That is if the range of the projectile should be simulating 60 m, how many pixels should that be?)

I am also not overjoyed by how the visuals came out. It's not bad but the resolution could be greatly improved although I am not 100% certain if that is an HTML canvas thing or if there is something I can do to make it look crisper. Some mild research has offered a few solutions but nothing has seemed to work thus far. 