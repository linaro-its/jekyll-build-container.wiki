By default, the build process does just that - runs Jekyll to build the site into the static HTML output. It can be useful, though, to have Jekyll serve the built content for checking before submitting upstream.

* Make sure you've read [Getting Started](Getting-Started)

* Run this command:
`JEKYLL_ACTION=serve ./build-site.sh`

If the site builds correctly, you will be able to browse to http://localhost:4000/ to validate the site.

