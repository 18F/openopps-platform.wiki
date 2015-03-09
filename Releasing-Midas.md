This assumes devel is a tracking branch of origin/devel

## 1. Make sure all is good
README should show green for continuous integration tests
```
git checkout devel
git fetch origin
git merge origin/devel
./tools/postgres/cleandb.sh
make init
make demo
make test
```
all should pass

review commits, prepare release notes
```
echo "since `git describe --abbrev=0`";git log `git describe --abbrev=0`..HEAD --format=%B > notes.text
```

## 2. udpate version number
```
git checkout devel
vi package.json
git add .
git commit -m "increment version to 0.0.X"
git push origin devel
```
## 3. merge to master
```
git checkout master
git merge devel
```
## 4. tag the release (add release notes in the tag annotation)
```
git tag -a 0.0.X
git push origin master --tags
```