## Make a release of an module

For the release process we use the `maven-release-plugin`.

### Prepare your settings.xml

Put the following into your settings.xml:

```
<server>
    <id>ossrh</id>
    <username>ossrh_username</username>
    <password>ossrh_password</password>
</server>
```

### Be up to date

Make sure you have committed/pushed your last changes, no untracked files and your workspace is clean `git status`.

```
[master][~/dev/work/zalando/stups/fullstop]$ git status
On branch master
Your branch is up-to-date with 'origin/master'.
nothing to commit, working directory clean
[master][~/dev/work/zalando/stups/fullstop]$
```

Also make sure you have the latest changes from remote `git pull origin <branch>`. Do a build of the module to release to make sure everything works `mvn clean install`.

### Prepare the module to release

If you aren't there yet, change into the module-directory you want to release. As an example we make an release of the `fullstop-plugin-api`

```
cd fullstop-apis/fullstop-plugin-api
```

Make sure your module is clean and there are no artifacts from older releases you did. You can do this with `mvn clean release:clean`

```
[INFO] Scanning for projects...
[INFO]
[INFO] ------------------------------------------------------------------------
[INFO] Building Fullstop -- Plugin API 0.9.1-SNAPSHOT
[INFO] ------------------------------------------------------------------------
[INFO]
[INFO] --- maven-clean-plugin:2.5:clean (default-clean) @ fullstop-plugin-api ---
[INFO] Deleting /Users/jbellmann/dev/work/zalando/stups/fullstop/fullstop-apis/fullstop-plugin-api/target
[INFO]
[INFO] ------------------------------------------------------------------------
[INFO] Building Fullstop -- Plugin API 0.9.1-SNAPSHOT
[INFO] ------------------------------------------------------------------------
[INFO]
[INFO] --- maven-release-plugin:2.5.2:clean (default-cli) @ fullstop-plugin-api ---
[INFO] Cleaning up after release...
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 4.120 s
[INFO] Finished at: 2015-07-31T09:59:28+02:00
[INFO] Final Memory: 16M/226M
[INFO] ------------------------------------------------------------------------
```

Then it is time to prepare the module to release with `mvn release:prepare`.

Maven requests some information from you about the version to release, the tag that should be used and what should the new version look like. Maven comes with defaults to use and these defaults matches our needs, everything configured in the fullstop parent-pom. So you can just 'enter' every step.

```
[INFO] Scanning for projects...
[INFO]
[INFO] ------------------------------------------------------------------------
[INFO] Building Fullstop -- Plugin API 0.9.1-SNAPSHOT
[INFO] ------------------------------------------------------------------------
[INFO]
[INFO] --- maven-release-plugin:2.5.2:prepare (default-cli) @ fullstop-plugin-api ---
[INFO] Verifying that there are no local modifications...
[INFO]   ignoring changes on: **/pom.xml.releaseBackup, **/pom.xml.next, **/pom.xml.tag, **/pom.xml.branch, **/release.properties, **/pom.xml.backup
[INFO] Executing: /bin/sh -c cd /Users/jbellmann/dev/work/zalando/stups/fullstop/fullstop-apis/fullstop-plugin-api && git rev-parse --show-toplevel
[INFO] Working directory: /Users/jbellmann/dev/work/zalando/stups/fullstop/fullstop-apis/fullstop-plugin-api
[INFO] Executing: /bin/sh -c cd /Users/jbellmann/dev/work/zalando/stups/fullstop/fullstop-apis/fullstop-plugin-api && git status --porcelain .
[INFO] Working directory: /Users/jbellmann/dev/work/zalando/stups/fullstop/fullstop-apis/fullstop-plugin-api
[INFO] Checking dependencies and plugins for snapshots ...
What is the release version for "Fullstop -- Plugin API"? (org.zalando.stups:fullstop-plugin-api) 0.9.1: :
What is SCM release tag or label for "Fullstop -- Plugin API"? (org.zalando.stups:fullstop-plugin-api) fullstop-plugin-api-0.9.1: :
What is the new development version for "Fullstop -- Plugin API"? (org.zalando.stups:fullstop-plugin-api) 0.9.2-SNAPSHOT: :

```

Maven then does a lot of stuff (building the module, tagging and more) and shows all on console. If everything went well you will see 'BUILD SUCCESS'.

```
[INFO] Working directory: /Users/jbellmann/dev/work/zalando/stups/fullstop/fullstop-apis/fullstop-plugin-api
[INFO] Executing: /bin/sh -c cd /Users/jbellmann/dev/work/zalando/stups/fullstop/fullstop-apis/fullstop-plugin-api && git ls-files
[INFO] Working directory: /Users/jbellmann/dev/work/zalando/stups/fullstop/fullstop-apis/fullstop-plugin-api
[INFO] Transforming 'Fullstop -- Plugin API'...
[INFO] Not removing release POMs
[INFO] Checking in modified POMs...
[INFO] Executing: /bin/sh -c cd /Users/jbellmann/dev/work/zalando/stups/fullstop/fullstop-apis/fullstop-plugin-api && git add -- pom.xml
[INFO] Working directory: /Users/jbellmann/dev/work/zalando/stups/fullstop/fullstop-apis/fullstop-plugin-api
[INFO] Executing: /bin/sh -c cd /Users/jbellmann/dev/work/zalando/stups/fullstop/fullstop-apis/fullstop-plugin-api && git rev-parse --show-toplevel
[INFO] Working directory: /Users/jbellmann/dev/work/zalando/stups/fullstop/fullstop-apis/fullstop-plugin-api
[INFO] Executing: /bin/sh -c cd /Users/jbellmann/dev/work/zalando/stups/fullstop/fullstop-apis/fullstop-plugin-api && git status --porcelain .
[INFO] Working directory: /Users/jbellmann/dev/work/zalando/stups/fullstop/fullstop-apis/fullstop-plugin-api
[INFO] Executing: /bin/sh -c cd /Users/jbellmann/dev/work/zalando/stups/fullstop/fullstop-apis/fullstop-plugin-api && git commit --verbose -F /var/folders/yr/rdjg6dlj3gn40j5rc_gq1q41v31p5w/T/maven-scm-401829728.commit pom.xml
[INFO] Working directory: /Users/jbellmann/dev/work/zalando/stups/fullstop/fullstop-apis/fullstop-plugin-api
[INFO] Executing: /bin/sh -c cd /Users/jbellmann/dev/work/zalando/stups/fullstop/fullstop-apis/fullstop-plugin-api && git symbolic-ref HEAD
[INFO] Working directory: /Users/jbellmann/dev/work/zalando/stups/fullstop/fullstop-apis/fullstop-plugin-api
[INFO] Executing: /bin/sh -c cd /Users/jbellmann/dev/work/zalando/stups/fullstop/fullstop-apis/fullstop-plugin-api && git push https://github.com/zalando-stups/fullstop.git refs/heads/master:refs/heads/master
[INFO] Working directory: /Users/jbellmann/dev/work/zalando/stups/fullstop/fullstop-apis/fullstop-plugin-api
[INFO] Release preparation complete.
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 08:10 min
[INFO] Finished at: 2015-07-31T10:24:56+02:00
[INFO] Final Memory: 15M/227M
[INFO] ------------------------------------------------------------------------
```

The last step is to perform the release with `mvn release:perform`. Maven will then checkout the sources tagged in the preparation-phase before from scm and do full build and if everything works install and deploy the fixed version artifact into a maven-repository (like your Company-Nexus, Company-Artifactory or Sonatype-OSS, Bintray).

```
jar.asc
    Uploaded: https://oss.sonatype.org:443/service/local/staging/deployByRepositoryId/orgzalando-1144/org/zalando/stups/fullstop-plugin-api/0.9.1/fullstop-plugin-api-0.9.1-sources.jar.asc (819 B at 7.0 KB/sec)
    [INFO]  * Upload of locally staged artifacts finished.
    [INFO]  * Closing staging repository with ID "orgzalando-1144".

    Waiting for operation to complete...
    ......

    [INFO] Remote staged 1 repositories, finished with success.
    [INFO] Remote staging repositories are being released...

    Waiting for operation to complete...
    ..........

    [INFO] Remote staging repositories released.
    [INFO] ------------------------------------------------------------------------
    [INFO] BUILD SUCCESS
    [INFO] ------------------------------------------------------------------------
    [INFO] Total time: 02:35 min
    [INFO] Finished at: 2015-07-31T10:35:16+02:00
    [INFO] Final Memory: 45M/399M
    [INFO] ------------------------------------------------------------------------
[INFO] Cleaning up after release...
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 02:43 min
[INFO] Finished at: 2015-07-31T10:35:16+02:00
[INFO] Final Memory: 15M/227M
[INFO] ------------------------------------------------------------------------
```

Cool, you released a module. Let's release the next one.

### If something goes wrong

Then you just do a rollback with `mvn release:rollback`. And also `mvn release:clean` is a good idea.

Does it really rollback everything? **No**.

Have a look at the Tags in your repository and be prepared to change the defaults when you run `mvn release:prepare` the next time.

That's it. Happy releasing.
