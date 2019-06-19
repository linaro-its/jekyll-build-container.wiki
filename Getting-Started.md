All of the scripts expect to be run with the repository directory as the current directory. So, for example, if you are building the Connect web site, you could do this:

    git clone git@github.com:Linaro/Connect.git
    cd Connect
    ./build-site.sh

By default:

* the build script will use the linaroits/jekyllsitebuild container tagged as "latest". If you want to make changes to the container and test them against a site build, set `JEKYLLSITEBUILD` to the desired tag.

* all gems used by the site build process will be saved in a directory called `.gems` in the current directory. If you are building multiple sites, you may want to create a directory elsewhere and set `GEM_HOME` to point to it, before running any script.

* the build script will put the output from the Jekyll build process in a directory called `built_site` inside the current (repo) directory. If you want the Jekyll output to go elsewhere, set `OUTPUT_DIR` before running the script.

* the site will be built as a staging site. If you want to build the production version, `JEKYLL_ENV` must be set to `production` (case-sensitive) before running any script.
