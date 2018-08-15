All of the scripts expect to be run with the repository directory as the current directory. So, for example, if you are building the Connect web site, you could do this:

    git clone git@github.com:Linaro/Connect.git
    cd Connect
    ./build-site.sh

By default, the tools will expect to find `source_dir` and `dest_dir` in the current directory. If you have a different setup, this can be overridden by setting the environment variables `SOURCE_DIR` and `DEST_DIR` **but** those directories must still be somewhere in the current directory. The reason is because that directory gets mounted within the Docker environment under `/srv` and if the directories are outside of the current directory, the container will not be able to access them.
