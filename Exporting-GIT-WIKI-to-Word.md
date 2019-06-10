# Install required programs

`apt-get update -y && apt-get install -y pandoc`

# Clone GIT repo & CD to it

```shell
git clone https://git.git.com/repo.wiki.git
cd repo.wiki
```

# Locate all picture files in wiki repo

`grep -ri '/uploads/' | cut -d"]" -f2 | cut -d"(" -f2 | cut -d")" -f1`

You will get output like this
```shell
/uploads/5a8fe7494982ff8bad0904b11a8bbd41/image.png
/uploads/5a122fc4c5329ab3d7783aab80ae69e2/image.png
/uploads/8e1073a2e11ec806048b327a6591ae42/image.png
/uploads/d733b9a680ea70aae2b4b6474aa26e64/image.png
/uploads/a6956c26ecfc4422ef8bfc5cc5bd642f/image.png
/uploads/fbfc4bad0b7235ac9e265778698de6c3/image.png
/uploads/1ff10c975c1768c57863a5cc36a7e052/image.png
```

# Download all the uploaded picture files and prepare them
The easiest way to do that is using loop over the results of previous command. 

First we have to export variable `BASE_REPO` which in our case is link to primary GIT repository for which wiki is created (NOTE: it's not the same repo as it is for wiki!!)
```shell
export BASE_REPO=https://git.git.com/repo.git
```

Now we have to loop over the result of all picture files found and get them from remote location using `wget`.

```shell
grep -ri '/uploads/' | cut -d"]" -f2 | cut -d"(" -f2 | cut -d")" -f1 | while read -r result ; do
  wget -q --show-progress $BASE_REPO$result --no-check-certificate --force-directories
done
```
Move the files you downloaded to your root /upload directory (it must be on /uploads!)
```bash
sudo mv git.git.com/repo/uploads /
```

#Generate word files from MD
```bash
find . -name '*.md' -exec sh -c 'pandoc $0 -f markdown -t docx -o $0.docx' {} \;
```
Now you have all the docx files generated for each .md file. 

# Create directory structure for new word files
```bash
jan@THINK-JAN:~/GIT/repo.wiki$ mkdir ../word_files
jan@THINK-JAN:~/GIT/repo.wiki$ cd ..
jan@THINK-JAN:~/GIT$ cp -r repo.wiki/* word_files/
jan@THINK-JAN:~/GIT$ cd word_files/
jan@THINK-JAN:~/GIT/word_files$ find -not -name "*.docx" -delete
jan@THINK-JAN:~/GIT/word_files$ cd ../repo.wiki/
jan@THINK-JAN:~/GIT/repo.wiki$ find -name "*.docx" -delete
```

# Known issues
Hyperlinks referencing other files are not correct (they should end with `.md.docx` but are not)