This is for guidance/information only. Limited to no support can be provided if you encounter problems trying to use this container under Windows 10.

There are, potentially, two ways to use the container: run it directly under Windows or run it under WSL (Windows Subsystem for Linux).

Running the container under Windows is, actually, the more straightforward option but you need to set up some environment variables in PowerShell first, e.g.:

```
Set-Item -path env:JEKYLL_ENV -value "staging"
Set-Item -path env:JEKYLL_CONFIG -value ("_config.yml,_config-"+$env:JEKYLL_ENV+".yml")
docker run --rm -it -p 4000:4000 -v ${pwd}/.gems:/gems -v ${pwd}:/srv/source linaroits/jekyllsitebuild:latest build-site.sh
```

If you want to test your own variant of the build container, replace `latest` with your own container's tag.

If you want to build and serve the site, define this environment variable:

    Set-Item -path env:JEKYLL_ACTION -value "serve"

and change the `docker run` command to this:

    docker run --rm -it -p 4000:4000 -e JEKYLL_ENV -e JEKYLL_CONFIG -e JEKYLL_ACTION -v ${pwd}/.gems:/gems -v ${pwd}:/srv/source linaroits/jekyllsitebuild:latest build-site.sh

### Notes

This approach will default to putting the desired gems inside the source repository directory. You can specify an alternative location if desired but, wherever the gems are placed, the directory must exist first otherwise you will get this error:

```
Error response from daemon: Mount denied:
The source path "<path>/.gems"
doesn't exist and is not known to Docker.
See 'C:\Program Files\Docker\Docker\Resources\bin\docker.exe run --help'.
```

You will also see messages like this being displayed:

```
`/srv/home` is not a directory.
Bundler will use `/tmp/bundler/home/unknown' as your home directory temporarily.
```

and

    Don't run Bundler as root. Bundler can ask for sudo if it is needed, and installing your bundle as root will break this application for all non-root users on this machine.

These are to be expected because of the way `bundle` is getting run from the Windows-execution of the container.
