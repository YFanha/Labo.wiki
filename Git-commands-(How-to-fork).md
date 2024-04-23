- Setup repository
	- Add other remote source repository (upstream)
- Pull from upstream
- Push on origin (YFanha/Labo.git)
# Cloning the repository
*fork of [CPNV-ES-MON1/LABO](https://github.com/CPNV-ES-MON1/Labo) made on github.com*
```bash
git clone https://github.com/YFanha/Labo.git
```
# Add a remote repository (teacher's)
*Default is origin*
```bash
git remote add upstream https://github.com/CPNV-ES-MON1/Labo.git
```
## List all currently remote connection
```bash
git remote -v

origin  https://github.com/YFanha/Labo.git (fetch)
origin  https://github.com/YFanha/Labo.git (push)
upstream        https://github.com/CPNV-ES-MON1/Labo.git (fetch)
upstream        https://github.com/CPNV-ES-MON1/Labo.git (push)

```

## Check status
```bash
git status

From https://github.com/CPNV-ES-MON1/Labo
 * branch            main       -> FETCH_HEAD
Updating 117f0c1..75d9e99
Fast-forward
 home.html | 12 ++++++++++++
 1 file changed, 12 insertions(+)
 create mode 100644 home.html

```
## Pull new content from upstream
*main = default branch*
*upstream = previously added remote source*
```bash
git pull upstream main
```
# Push
```bash
// add files
git add .

// Commit 
git commit -m "add html pages"

// Push
git push
```