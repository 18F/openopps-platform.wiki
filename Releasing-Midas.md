This assumes devel is a tracking branch of origin/devel

## 1. udpate version number
```
git checkout devel
git fetch origin
git merge origin/devel
vi package.json
git add .
git commit -m "increment version to 0.X"
git push origin devel
```
## 2. merge to master
```
git checkout master
git merge devel
```
## 3. tag the release (add release notes in the tag annotation)
```
git tag -a 0.0.16
git push origin master --tags
```