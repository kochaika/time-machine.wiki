```shell
SetFile -d '04/14/1993 12:00:00' README.md
touch -mt 199304141200 README.md
GIT_COMMITTER_DATE="1993-04-14T12:00:00" git commit --date="1993-04-14T12:00:00" -m "Time machine"
```