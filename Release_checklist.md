This is the checklist for the release of Darkserver.

## For 1.0 release 


- 
- [x] Build the new rpm on Koji
- [x] Import the rpm and any dependency to Fedora infra repo 
      - [x] http://koji.fedoraproject.org/koji/buildinfo?buildID=708946 For python-elfdata
      - [x] http://koji.fedoraproject.org/koji/buildinfo?buildID=708926 python-retask 
      - [x] http://koji.fedoraproject.org/koji/taskinfo?taskID=12701552 darkserver

- [x] Create the outage [ticket](https://fedorahosted.org/fedora-infrastructure/ticket/5076) and the mail [SOP](https://infrastructure.fedoraproject.org/infra/docs/outage.rst)
- [ ] Update ansible repo as required (including staging details)
- [ ] Create a staging environment.
- [ ] Send out update that everything is okay.
