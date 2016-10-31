##### Create new branch
```sh
gco -b ken/feature/x
ggpush
```

>> make code modification

##### Commit files
```sh
gst
git add “whatever here”
gcmsg “Feature #X” .
```

>> create pull request

##### Go back to develop branch
```sh
gco develop 
```