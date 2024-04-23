>- Setup repository
>	- Add other remote source repository (upstream)
>- Pull from upstream
>- Push on origin (YFanha/Labo.git)
# 1. Cloning the repository
*fork of [CPNV-ES-MON1/LABO](https://github.com/CPNV-ES-MON1/Labo) made on github.com*
```bash
git clone https://github.com/YFanha/Labo.git
```
# 2. Add a remote repository (teacher's)
*Default is origin*
```bash
git remote add upstream https://github.com/CPNV-ES-MON1/Labo.git
```
## List all remotes connections in the local git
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

From https://github.com/CPNV-ES-MON1/Labo
 * branch            main       -> FETCH_HEAD
Updating 117f0c1..75d9e99
Fast-forward
 home.html | 12 ++++++++++++
 1 file changed, 12 insertions(+)
 create mode 100644 home.html

```
# 3. Push new content
- Add new files for the commit
```bash
git add .
```
- Check status
```bash
git status
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
        new file:   help.html
```
- Commit the new changes
```bash
git commit -m "add html pages"
```
- Publish the changes to the repository (default remote is origin)
```bash
git push
```