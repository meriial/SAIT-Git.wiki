> This assumes that you have an EC2 instance already installed and running.

## Install Git

1- SSH into your EC2 with 

```
ssh -i /c/path/to/your/key.pem ec2-user@your.ip.address.here
```

2- Install git with

```
sudo yum install -y git
```

3- Test that git is running with

```
git
```

## Clone Your Repo

4- Change directory to the apache document root

```
cd /var/www/html
```

5- Clone your repo into that directory with

```
git clone YOUR-REPO-URL .
```

e.g.

```
git clone git@bitbucket.org:meriial/sqola.git .
```

> Note that the trailing dot (`.`) is important. It tells git to put the repo _in this directory_ rather than make a new directory. Try it without the dot to see the difference.

## Dealing With Errors

IF you get the error `fatal: destination path '.' already exists and is not an empty directory.`, that is because you already have files in that directory that you need to remove. Something like...

```
rm index.html
```

should do the trick

## Permission Denied

If you get

```
Permission denied (publickey).
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
```

then you need to set up an SSH key.

[[ How to set up an SSH key on an EC2 instance ]]

## Clone Again

After installing your key on BitBucket, you should be able to clone your repo now. You can run

```
ls -la
```

To ensure that your files are all there. You should also see the `.git` directory, showing that it is, indeed, a git repo.

## The Happy Path

* **ON YOUR LOCAL MACHINE**
* make a change
* `git add .`
* `git commit -m "REAL MESSAGE"`
* `git push origin master`
* **ON YOUR EC2 MACHINE**
* `cd /var/www/html`
* `git pull`

Lather, rinse, repeat. This is the cycle you will use for deploying changes to your EC2 machine.
