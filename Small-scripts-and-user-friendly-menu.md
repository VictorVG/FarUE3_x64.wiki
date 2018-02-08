## Simple add-on in to Far user menu (F2) for use Git:

Russian:
```
G:   Git
{
F:   Добавить файл в индекс для коммита
     git add !.! -u
L:   Добавить в индекс группу файлов для коммита
     git add !& -u
--:  
C:   Создать коммит
     git commit -m "!?Комментарий?!"
T:   Создать тэг
     git tag -a "!?ИМЯ?!" -m "!?КОММЕНТ?!"
D:   Удалить тэг
     git tag !?ТЭГ?! -d
     git push origin master -tag
--:  
P:   Закомитить
     git push origin master
R:   Опубликовать релиз
     git push origin master --tag
}
```
English:
```
G:   Git
{
F:   Prepare file to commit
     git add !.! -u
L:   Prepare file group for commit
     git add !& -u
--:  
C:   Make commit
     git commit -m "!?Comment?!"
T:   Make tage
     git tag -a "!?Name?!" -m "!?Comment?!"
D:   Delete tage
     git tag !?Tag?! -d
     git push origin master -tag
--:  
P:   Commit
     git push origin master
R:   Publish release
     git push origin master --tag
}
```