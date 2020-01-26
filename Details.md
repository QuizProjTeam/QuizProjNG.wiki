Quick setup — if you’ve done this kind of thing before
or	
HTTPS
SSH
https://github.com/laomao314/QuizProjNG.git
Get started by creating a new file or uploading an existing file. We recommend every repository include a README, LICENSE, and .gitignore.

…or create a new repository on the command line
echo "# QuizProjNG" >> README.md
git init
git add README.md
git commit -m "first commit"
git remote add origin https://github.com/laomao314/QuizProjNG.git
git push -u origin master
…or push an existing repository from the command line
git remote add origin https://github.com/laomao314/QuizProjNG.git
git push -u origin master
…or import code from another repository
You can initialize this repository with code from a Subversion, Mercurial, or TFS project.

 ProTip! Use the URL for this page when adding GitHub as a remote.
© 2020 GitHub, Inc.


$ ssh-keygen -t rsa -b 4096 -C "fanren2000@gmail.com"


$ ssh -T git@github.com

$git fetch

$git pull origin QuizProjectNG_B1

$git pull origin master

$git log

Type letter "q" to exit the log message

$ git log --oneline --graph --decorate --all

$ git tag -a v0.2 -m "0.2 release" 2775f5c

$ git push --tags

$ git tag -d "first-tag"

$ git push origin :first-tag

$ git clone https://github.com/fanren2000/QuizProjectNG.git

