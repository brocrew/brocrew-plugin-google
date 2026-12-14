# Google plugin for BroCrew

This repository is a clean source export of the Google plugin maintained and integration-tested with BroCrew. It contains no app history, no Google sign-in and no mail or files. Its release workflow builds the archive for macOS arm64, runs the tests against made-up mailboxes and Drives, and emits the entry for BroCrew’s plugin list. Users install from Settings → Plugins and sign in with Google in their own browser; they run no commands and supply no key or token.

The Google client id and secret of BroCrew’s Desktop-app client are not in this source. The release workflow takes them from one repository secret and builds them into the archive. Google says a Desktop app’s secret is not confidential, and the archive is public.
