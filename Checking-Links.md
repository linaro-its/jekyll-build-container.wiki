# WORK IN PROGRESS - NOT CURRENTLY IN PLACE

Run the script:

    ./check-links.sh

This will run Linaro's link checker script against the built site. The link checker is also run against Pull Requests to make sure that contributions do not contain any broken links, so it is advisable to run this script before creating a PR.

The script can take a number of parameters (with the .sh version of the parameter in brackets):

- `--redirects (-r)`: points to a CSV file of URL redirects. Please note that this is now deprecated as Linaro is using a Lambda script with CloudFront to handle redirects earlier in the web browsing pipeline. Local content should be pointing at the correct destinations at all times and not rely on redirects to work.

- `--skippath (-s)`: specifies a directory to be ignored by the link checker. This is used where a folder contains legacy documents known to have link issues. For PowerShell, use comma-separated values. For Bash, use -s as many times as needed.

- `--verbose (-v)`: for PowerShell, takes an integer to specify how verbose the output should be. For Bash, use -v multiple times to increase verbosity.

- `--file (-f)`: specifies a file to be tested. If used, everything else is ignored. For PowerShell, use comma-separated values. For Bash, use -f as many times as needed.

- `--nointernal`: a flag to tell the link checker to skip checking of internal references.

- `--noexternal`: a flag to tell the link checker to skip checking of external references.
