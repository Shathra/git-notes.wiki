`git log --oneline --decorate --graph --all`

pre-commit hook to block committing a file that contains "TODO" literal.

```
#!/bin/sh

for FILE in `git diff-index -p -M --name-status HEAD -- | cut -c3-` ; do
    if [ "grep 'TODO' $FILE" ]
    then
        echo $FILE ' contains TODO'
        exit 1
    fi
done
exit
```