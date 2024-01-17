You can sign your commits to verify that they've come from you, for added security ([docs](https://git-scm.com/book/en/v2/Git-Tools-Signing-Your-Work)). This is done by generating GPG keys on your computer and then adding them to your github account [keys](https://github.com/settings/keys) so that github can mark your signed commits as verified from your user.

An example of verified commits can be seen where PRs are merged, they get signed by github itself and identified with the green "verified" label in the commit history; https://github.com/marksweb/django-nh3/commits/main/

Those commits where "verified" is not seen are commits directly to the branch without a signature.

## Creating a GPG key

This whole process can be completed from the command line using brew, but this guide will follow a less technical approach. If you'd rather take the command line approach, the github docs should help lead the way starting [here](https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification#gpg-commit-signature-verification)

You can download the GPG software [here](https://gpgtools.org/)

Once installed, GPG Suite should open up with the option for creating a new key pair.

**Note:** Make sure you match the name and email address that you will be committing to git with. You can check these from the command line:

```
❯ git config --global user.name
Mark Walker

❯ git config --global user.email
mwalker@github.com
```

If you need to change these details, you can do it as follows:

```
❯ git config --global user.name "My Name"

❯ git config --global user.email "my_email@github.com"
```

## Configuring git with a GPG key

Run the following to find your new key's details:

```
gpg --list-secret-keys --keyid-format LONG
```

The output will be in the format:

```
/Users/mark/.gnupg/pubring.kbx
------------------------------
sec   rsa4096/FA73688DD0245D23 2023-02-14 [SC] [expires: 2027-02-14]
      027526A7B72A53BB7E424B85FA73688DD0245D23
uid                 [ultimate] Mark Walker <mwalker@github.com>
ssb   rsa4096/97CB8355E887110F 2023-02-14 [E] [expires: 2027-02-14]
```

The part of this required by git is in the first line following the `/`, `FA73688DD0245D23`. You need to add this to your `~/.gitconfig` as the signing key for your user:

```
git config --global user.signingkey FA73688DD0245D23
```

**Note:** Optionally you could create a key per repository and omit the `--global` part of the above command, running it within a repository to associate the key with only that one repo.

## Adding a GPG key to github

Next the GPG key needs to be added to github which can be done [here](https://github.com/settings/gpg/new)

From GPG Suite you can right-click on your key and select `export` to save a file to your computer. Open that file and copy it's contents to create the key in your github account.

## Signing git commits

You can now start to sign your commits. This can be turned on globally with the following:

```
git config --global commit.gpgsign true
```

Or you can optionally sign a commit with the `-S` flag e.g.:

```
git commit -S -m 'This commit is signed'
```