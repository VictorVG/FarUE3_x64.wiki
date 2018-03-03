I add partial Git support in to Git menu as sub-menu on to main UserMenu:
```
G:   Git
{
F:   Select for commit
     git add !& -u
N:   Add to index
     git add !&
--:
E:   Delete files or dir
     git rm !& -f!?$rec$Recursive (r)? !
     git:commit
     git push origin HEAD -f
--:
C:   Commit
     git:commit
U:   Undo to commit
     git reset --hard HEAD !$hash$?Commit hash? !
Y:   Undo repository to commit
     git reset --hard HEAD !$hash$?Commit hash? !
     git push origin HEAD -f
Z:   Undo last commit
     git commit --amend
--:
A:   Delete local tag
     git tag -d !?$Name$Tag name?!
D:   Delete remote tag
     git push !?$Name$Tag name?! -d
G:   Upload all tag
     git push origin --tag
T:   Make tag
     git tag -a "!?$Name$Tag name?!" -m "!?$Comment$Comment?!"
V:   View local tag list
     edit: < git tag -l
--:
B:   Branch tools
     git:branch
H:   Repair HEAD detached
     git checkout HEAD@{1}
I:   Commits history
     git:log
K:   Check status
     Git status
L:   Current file history
     lua:eval("Plugin.Command('BE0B1498-4234-4BE1-B257-7653CAF4F091','log ' .. APanel.Current)")
M:   Merge to current branch
     git merge !?$src$Source branch?master!
O:   Selected files history
     edit: < git log !&
--:
P:   Upload commit
     git push origin HEAD !?$key$Push: additional key? !
R:   Upload release
     git push origin HEAD !?$key$Push: additional key? !
     git push origin HEAD --tag !?$keyt$Tag: additional key? !
S:   Delete release
     @set tg=!?$Name$Tag name?!
     git tag -d %tg%
     git push origin -d -f %tg% -d
     @set tg=
W:   Release master
     git add !& -u
     git commit -m "!?$Comment$Comment?!"
     git tag -a "!?$Name$Name?!" -m "!?$Comment$Comment?!"
     git push origin HEAD !?$key$Push additional key? !
     git push origin HEAD --tag !?$keyt$Tag: additional key? !
     edit:<sha256sum !&
}
```
(is current code) and GitShell plug-in by MaxRusov (big thanks on this plug-in!) see examples:

![GitShell examples](https://github.com/VictorVG/FarUE3_x64/blob/wiki/img/GitShell.png)

Plug-in GitShell required plug-in Visual Compare v1.18 or never and use for browse Git repository. All git command whats don't include in to menu mast running on Far command prompt for prevent any errors.

Also for Git support I write as example little macros _GitGs v1.0 for Far 3.0 b4400+_ used hotkey _AltShiftG_
```
-- v1.0, Initial release
-- VictorVG @ Viksoft.Ru, 02.03.2018 21:53:58 +0300

Macro{
  id="13B9E07D-B81D-458F-800E-C5E7DFCA0637";
  area="Shell";
  key="AltShiftG";
  description="Cleanup unnecessary files and optimize the local repository";
  flags="EnableOutput NoSendKeysToPlugins";
  priority=50;
  action=function() Far.DisableHistory(-1) mf.print("git gc") Keys("Enter") end;
}
```





