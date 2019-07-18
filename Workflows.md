Not all team members are experienced with git yet, so here is a short rundown of common workflows

## New Branch
```
git checkout -b feat/newfeature
<make changes>
go run . // maybe ng serve
firefox localhost:8000
<check if changes are working as intended>
git add changed.files
git commit -m 'message'
git push -u origin feat/newfeature
<make changes>
...
```