# How to send the patches?
## <a href="http://socware.net/?page_id=288"> Become a developer</a>

## Git commit your modification
## Generate the patches by git format-patch
```
$>git fetch origin
$>git rebase origin/master
$>mkdir -p patch
$>git format-patch -o patch origin/master
```
## Send the patches
```
git send-email --to socware.help@gmail.com --to hypercos@freelists.org patch/*
```
