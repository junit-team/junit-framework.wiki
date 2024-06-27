## Preparations

- [ ] Ensure the composability of all extension APIs in JUnit Jupiter.
  - Requirements: A concrete extension must be able to implement all extension APIs supported by JUnit Jupiter without any naming conflicts or ambiguities with regard to method names or method signatures.
  - Manual inspection: although `ExtensionComposabilityTests` should catch any violations of the above requirements, it is recommended to update the `KitchenSinkExtension` in order to perform a manual inspection with the aid of a pair of human eyes.
- [ ] Release [@API Guardian](https://github.com/apiguardian-team/apiguardian/wiki/Releasing) and change `apiGuardianVersion` in `gradle/libs.versions.toml` accordingly, if necessary.
- [ ] Release [ota4j](https://github.com/ota4j-team/opentest4j/wiki/Releasing) and change `ota4jVersion` in `gradle/libs.versions.toml` accordingly, if necessary.

## Release

- [ ] Change `version`, `platformVersion`, and `vintageVersion` in `gradle.properties` to the versions about to be released
- [ ] Change release date in Release Notes
- [ ] Change release date in `README.MD`
- [ ] Commit with message "Release ${VERSION}"
- [ ] Execute `./gradlew --no-build-cache --no-configuration-cache clean build publish closeSonatypeStagingRepository`
- [ ] Sanity check the actual contents of the generated Maven POMs
- [ ] Update [junit5-samples](https://github.com/junit-team/junit5-samples) to use released version and create a branch for the released version (e.g. `r5.0.0-M1`) by running `java src/Updater.java ${VERSION}`
  - The branch must be the same as for the `junit5` repo; otherwise, links in the User Guide will be broken.
  - Run `java src/Builder.java` to ensure there's no error reported.
  - Update the snapshot version in the snapshot-specific build files to match the release that's currently being worked on.
- [ ] Ensure the artifacts in the staging repo can be consumed using Gradle and Maven 
- [ ] Release staging repo on [Nexus](https://oss.sonatype.org/)
- [ ] Tag current commit (e.g. `r5.0.0-M1`)
- [ ] Publish Javadoc and User Guide to GitHub pages
  - For GA releases: `./gradlew --no-build-cache --no-configuration-cache -Pdocumentation.replaceCurrentDocs clean gitPublishPush`
  - For milestones/RCs: `./gradlew --no-build-cache --no-configuration-cache clean gitPublishPush`
- [ ] Sanity check that the generated PDF for the User Guide is not corrupt
- [ ] Change `version`, `platformVersion`, and `vintageVersion` properties in `gradle.properties` in `main` to new development versions and commit with message "Back to snapshots for further development" or similar
- [ ] If this is a major release, update the [security policy](https://github.com/junit-team/junit5/blob/main/SECURITY.md) and commit with message "Update security policy to reflect 5.x release" or similar
- [ ] Create release notes for the subsequent release from the template, if applicable
- [ ] Push `main` and all tags to GitHub
- [ ] Edit release description on [GitHub](https://github.com/junit-team/junit5/releases): Link to User Guide and Javadoc for current version
- [ ] Close milestone in [GitHub issues](https://github.com/junit-team/junit5/milestones)
- [ ] Drink some beer until release is on Maven central 🍻
```zsh
VERSION=5.11.0-M1
URL=https://repo1.maven.org/maven2/org/junit/jupiter/junit-jupiter-api/$VERSION/junit-jupiter-api-$VERSION.pom
until curl --output /dev/null --silent --head --fail $URL; do
    printf '.'
    sleep 5
done
notify-send -u critical -i software-update-available "Release $VERSION published"
```
- [ ] Update [JBang catalog](https://github.com/junit-team/jbang-catalog/blob/main/jbang-catalog.json)
- [ ] Push samples release branch and main, if applicable, to GitHub
- [ ] Tweet about the new release from junitteam