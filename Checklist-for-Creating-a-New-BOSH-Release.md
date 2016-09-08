## Checklist for Creating a New Release

Do **not** click the checkboxes on this page.  This is the template you will be copying.
-  Click on Edit and copy the numbered steps below.
-  Click on the Issues tab.  Click on New Issue.  
-  Title the new issue *Create PowerDNS BOSH Release 4.x.y*.  Paste the numbered steps into the Issue.

============ Cut and paste everything below this line ============

### Everything below is a work-in-progress

## Checklist for Creating a New Release

1. Download the new version's source code
  * [ ] download tarball to `~/Downloads`
```bash
export PDNS_VERSION=4.0.1
cd ~/workspace
git clone git@github.com:cloudfoundry-community/pdns-release.git
cd ~/workspace/pdns-release
git pull -r # unnecessary on a freshly-cloned release
mkdir -p src/pdns
curl -L https://downloads.powerdns.com/releases/pdns-${PDNS_VERSION}.tar.bz2 \
  -o ~/Downloads/pdns-${PDNS_VERSION}.tar.bz2
```
1. Update PowerDNS BOSH package
  * [ ] update all occurrences of 4.0.0 to 4.0.1
```bash
cd ~/workspace
git clone git@github.com:cloudfoundry-community/pdns-release.git
cd ~/workspace/pdns-release
git pull -r # unnecessary on a freshly-cloned release
curl -L https://downloads.powerdns.com/releases/pdns-4.0.1.tar.bz2 \
  -o ~/Downloads/pdns-4.0.1.tar.bz2
```

We need to update our PowerDNS package to update all occurrences of 4.0.0 to
4.0.1; use `git diff` to double-check our work.

```bash
find packages/pdns -type f -print0 |
  xargs -0 perl -pi -e 's/pdns-4.0.0/pdns-4.0.1/g'
git diff
```

Add the blob:

```bash
bosh add-blob ~/Downloads/pdns-4.0.1.tar.bz2 pdns/pdns-4.0.1.tar.bz2
```

Remove the old blob:

```bash
vim config/blobs.yml # delete `pdns-4.0.0.tar.bz2` stanza
```

Create development release and upload:

```bash
bosh create-release --force
bosh upload-release
bosh -d pdns deploy manifests/bosh-lite.yml --recreate
```

Test:

```bash
dig +short SOA example.com @10.244.8.64
  ns1.example.com. ahu.example.com. 2008080300 1800 3600 604800 3600
```

Create the final release (bosh.io notes
[here](http://bosh.io/docs/create-release.html#final-release)):

```bash
bosh blobs # double-check you have the blobs needed and no extraneous
```

Copy the `private.yml` file into place:

```bash
cp wherever-you-store-your-secret/private.yml config/
```

Upload the blobs:

```bash
bosh upload-blobs
```

Create the final release; include the tarball which we will upload to GitHub.
Make the version correspond to the PowerDNS version:

```bash
bosh create-release --final --tarball --version 4.0.1 --force
```

Check your changes in and commit:

```bash
git add -N .
git add -p
git commit -m 'PowerDNS release 4.0.1'
git tag v4.0.1
```

Deploy and test one last time:

```bash
bosh upload-release
bosh -d pdns deploy manifests/bosh-lite.yml --recreate
dig +short SOA example.com @10.244.8.64
  ns1.example.com. ahu.example.com. 2008080300 1800 3600 604800 3600
```

Push your changes to GitHub:

```bash
git push
git push --tags
```

Create a new release on GitHub; upload the release tarball
(`releases/pdns/pdns-4.0.1.tgz`)



1. Close this Issue