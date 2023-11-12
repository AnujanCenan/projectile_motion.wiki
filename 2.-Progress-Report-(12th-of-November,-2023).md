Progress for the project has been a little bit slow since I've got exams coming up and I have come across some challenges but I am starting to work through them. The most recent thing that I have been focusing on is getting the cannon to change its angle of elevation when a user clicks and drags the cannon. 
    The challenge I was facing was that when I drew the cannon I returned its coordinates on the canvas. I assumed these coordinates referred to the outer corners of the cannon. However, in reality, the outer corners of the cannon were formed by the outer border/outline which I had drawn whereas the coordinates I was returning in my draw cannon function basically pretended that the border didn't exist and returned the inner corners instead. So now I am working on the math to find the outer corners given the inner corners. 

From there, once I get the correct cannon coordinates I should be able deduce whether a user click is located on the cannon body or not.

Other functionalities that I have been considering are
- variable cannon colours
- variable projectile types 
- variable backgrounds
- variable target

More importantly though, after I am able to get the launch angle changing, I need to be able to allow for user inputs for **projectile speed**.
