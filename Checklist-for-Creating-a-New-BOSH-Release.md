## Checklist for Creating a New Release

Do **not** click the checkboxes on this page.  This is the template you will be copying.
-  Click on Edit and copy the numbered steps below.
-  Click on the Issues tab.  Click on New Issue.  
-  Title the new issue *Create PowerDNS BOSH Release 4.x.y*.  Paste the numbered steps into the Issue.

============ Cut and paste everything below this line ============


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
1. Close this Issue