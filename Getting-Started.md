All of the scripts expect to be run with the repository directory as the current directory. So, for example, if you are building the Connect web site, you could do this:

    git clone git@github.com:Linaro/Connect.git
    cd Connect
    ./build-site.sh

By default:

* the tools will expect to find `source_dir` and `dest_dir` in the current directory. If you have a different setup, this can be overridden by setting the environment variables `SOURCE_DIR` and `DEST_DIR` **but** those directories must still be somewhere in the current directory. The reason is because that directory gets mounted within the Docker environment under `/srv` and if the directories are outside of the current directory, the container will not be able to access them.

* the site will be built as a staging site. If you want to build the production version, `JEKYLL_ENV` must be set to `production` (case-sensitive) before running any script.

* all gems used by the site build process will be saved in a directory called `.gems` in the current directory. If you are building multiple sites, you may want to create a directory elsewhere and set `GEM_HOME` to point to it, before running any script. Note that **unlike** `SOURCE_DIR` and `DEST_DIR`, `GEM_HOME` can point to any folder on your system and the scripts will tell Docker how to find it.
