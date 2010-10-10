* `mvn clean site`
* `mkdir ../tmp`
* `cp -Rf target/site/* ../tmp/`
* `git checkout gh-pages`
* `rm -Rf *`
* `cp -Rf ../tmp/* .`
* `git add .`
* `git commit -m"Ny site-generering"`
* `git push origin gh-pages`
