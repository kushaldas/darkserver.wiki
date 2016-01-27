This is the checklist for the release of Darkserver.

## For 1.0 release 


- [ ] Tag the release on github
- [ ] Build the new rpm on Koji
- [ ] Import the rpm and any dependency to Fedora infra repo 
      - [ ] http://koji.fedoraproject.org/koji/buildinfo?buildID=708946 For python-elfdata
      - [ ] http://koji.fedoraproject.org/koji/buildinfo?buildID=708926 python-retask 
- [ ] Create the outage ticket and the mail [SOP](https://infrastructure.fedoraproject.org/infra/docs/outage.rst)
- [ ] Update ansible repo as required
- [ ] Send out update that everything is okay.
