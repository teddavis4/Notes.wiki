#### Start 4 up to 16 rsync threads
```
ls | sed -e "s/'/\\'/g" | xargs -P4 -I% find ./% -type f -print0 | tee | xargs -0 -P4 -I% rsync -avzPR --stats % ~/ggg/ | time tee /tmp/rsync_timed
```