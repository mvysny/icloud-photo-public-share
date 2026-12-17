# Releasing

To release the library to Maven Central:

1. Edit `build.gradle.kts` and remove `-SNAPSHOT` in the `version=` stanza, e.g. "0.4"
2. Edit `README.md`: bump the version in the snippet under "Include in your project" to match the release,
   and add a line to "Compatibility" if the supported JDK or Android version changed.
3. Run `JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64 ./gradlew clean build publish closeAndReleaseStagingRepositories`
4. (Optional) watch [Maven Central Publishing Deployments](https://central.sonatype.com/publishing/deployments) as the deployment is published.
5. Commit with the commit message of simply being the version being released, e.g. "0.4"
6. git tag the commit with the same tag name as the commit message above, e.g. `0.4`
7. `git push`, `git push --tags`
8. Add the `-SNAPSHOT` back to the `version=` while increasing the version to something which will be released in the future,
   e.g. 0.5-SNAPSHOT, then commit with the commit message "0.5-SNAPSHOT" and push.
