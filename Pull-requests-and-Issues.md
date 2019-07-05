Issues with the Dockerfile and any of the scripts stored in the Dockerfile should be raised [here](https://github.com/linaro-its/jekyll-build-container/issues/new).

If a site isn't building, please raise an issue on the repo of the site concerned.

Please note that **all** pull requests against this repository will trigger Linaro's Bamboo server to build a test container and run it against all of our web sites. **No** pull requests will be accepted if those tests fail.

Please also note that the test process can take a long time, so you are **strongly** advised to have thoroughly tested any proposed changes locally on your own system before raising a pull request.

It is also important to understand that any new gems or modified versions of gems must be incorporated into the Dockerfile **and a new container build on Bamboo** before you raise a corresponding pull request against the web site you are modifying. Failure to do so may result in Bamboo not being able to build your modified web site if the gems are missing from the container.
