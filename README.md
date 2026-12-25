# Google plugin for BroCrew

Lets BroCrew’s agents read Gmail, write Gmail drafts and use Google Drive in the accounts you link, on macOS (Apple silicon). Install it in BroCrew from Settings → Plugins and sign in with Google in your own browser.

This repository holds the plugin’s source, its tests, which use made-up mailboxes and Drives, and its releases. The source is developed in [brocrew/brocrew](https://github.com/brocrew/brocrew), so please open issues and pull requests there.

The Google client id and secret of BroCrew’s Desktop-app client are not in this source. The release workflow takes them from one repository secret and builds them into the archive. Google says a Desktop app’s secret is not confidential, and the archive is public.
