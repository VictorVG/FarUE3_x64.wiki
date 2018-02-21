I add partial Git support: add Git sub-menu in to main UserMenu:
```
G:   Git
{
N:   Add file to index
     git add !.!
S:   Add files to index
     git add !&
--:  
F:   Add file to commit
     git add !.! -u
L:   Add files to commit
     git add !& -u
C:   Create commit
     git commit -m "!?Commet?!"
Z:   Undo last commit
     git commit --amend
U:   Git undo to commit
     git reset --hard !?Commit?!
--:  
T:   Create tag
     git tag -a "!?Name?!" -m "!?Comment?!"
D:   Delete tag
     git tag -d !?Tag?!
     git push origin master --tag
--:  
A:   Git check status
     Git status
H:   Repair HEAD detached
     git checkout HEAD@{1}
P:   Upload commit
     git push origin master
R:   Create release
     git push origin master --tag
}
```
and GitShell plug-in by MaxRusov (big thanks on this plug-in!) see examples:

![GitShell examples](https://user-images.githubusercontent.com/906886/36373892-962c1680-157a-11e8-8ae3-1473e4932462.png)

Plug-in GitShell required plug-in Visual Compare v1.18 or never and use for browse Git repository. All git command whats don't include in to menu mast running on Far command prompt for prevent any errors.

