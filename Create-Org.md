## Overview

An organization is the top-level container for all Divyam entities — service accounts, model providers, selectors, and evaluations. You need to create one before anything else.

---

## Create an Organization

```bash
divyam org create -e $DIVYAM_ENDPOINT -u $DIVYAM_ADMIN_USER -p $DIVYAM_ADMIN_PASSWD \
  --name <your org name>
```

Expected output:

```
┌──┬───────────────────────┬────────┐
│Id│Name                   │Security│
│  │                       │Policy  │
├──┼───────────────────────┼────────┤
│2 │<your org name>        │        │
└──┴───────────────────────┴────────┘
```

Note the `Id` from the first column and export it for use in further commands:

```bash
export DIVYAM_ORG_ID=2
```
