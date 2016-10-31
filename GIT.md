##### Create new branch and make code modifications
```sh
gco -b ken/feature/x
ggpush
# make code modification
```

##### Commit files
```sh
gst
git add “whatever here”
gcmsg “Feature #X” .
ggpush
# create pull request
```

##### Go back to develop branch and pull
```sh
gco develop 
ggpull
```