## .gittemplate

Um uns zu helfen verständliche Commitmessages zu schreiben, haben wir uns darauf geeinigt das gittemplate zu anzupassen.
dies geht mit:
(im root-directory von unserem repo)
```cmd
git config --local commit.template C:\path\to\our\repo\.gittemplate
```

## WIP: Ändern des editors von commit messages

Da nicht jeder von uns vim-keybindings beherrscht
kann man den editor von git commit messages ändern.

notepad wuerde sich hier anbieten (weil light-weight --> keine lange ladezeiten)
```cmd
git config --local core.editor notepad
```