Here are a few git commands.

+ gitk fname

To pop various windows with history, comparisons, etc. 

+ git log  

For logs of the changes made to the branch

+ git diff MOM6  

to see what files differ. 

+ git submodule update src/SIS2  

An example of updating to a new submodule that has evolved outside of our main development path.  Updating all submodules is necessary to ensure that local changes are compatible across all the submodules.     

+ From MOM6-examples/ 

git add src/MOM6  
git commit src/MOM6   

in order to update the submodule MOM6 that is held inside MOM6-examples.  

For other workflow procedures see [[Workflow for developers]].