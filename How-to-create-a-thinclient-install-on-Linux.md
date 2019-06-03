Create a new folder for the install, copy in the .tgz file for the Maya install, run the ../tools/thinclient_installer.py which will extract all the files, generate a pitfile, generate a thinclient.xml and a run.sh file.

This script assumes you're installing shipping software, in case you're using it to install a prerelease it will try to register Maya using [version].0.0.F instead of [version].0.0.P, just edit the adlmreg line that gets printed and run it again .
It also identifies the release and product key based on the number in the maya rpm file, for releases like 2016 Extension 2 that doesn't work well...

In order to not install any software it extracts all files from the rpm files using: rpm2cpio [rpm file]| cpio -idm

Needs some more work for Arnold and Bifrost.