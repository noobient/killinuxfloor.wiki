Verify you committed everything you wanted.

Close the relevant milestone.

Switch to `changelog` branch, and update it based on the commit log.

Merge the changes back to master.

Then:

```
export VERSION="1.0"
git tag -a v${VERSION} -m "${VERSION} release"
git push
git push --tags
```

[Create a new release](https://github.com/bviktor/killinuxfloor/releases/new):

* Tag version: v1.0
* Release title: killinuxfloor 1.0

Then

* Post to site with changelog
* Post to Twitter
* Post to Reddit
