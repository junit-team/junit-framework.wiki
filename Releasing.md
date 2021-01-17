## Preparations

- [ ] Ensure the composability of all extension APIs in JUnit Jupiter.
  - Requirements: A concrete extension must be able to implement all extension APIs supported by JUnit Jupiter without any naming conflicts or ambiguities with regard to method names or method signatures.
  - Manual inspection: although `ExtensionComposabilityTests` should catch any violations of the above requirements, it is recommended to update the `KitchenSinkExtension` in order to perform a manual inspection with the aid of a pair of human eyes.
- [ ] Release [@API Guardian](https://github.com/apiguardian-team/apiguardian/wiki/Releasing) and change `apiGuardianVersion` in `gradle.properties` accordingly, if necessary.
- [ ] Release [ota4j](https://github.com/ota4j-team/opentest4j/wiki/Releasing) and change `ota4jVersion` in `gradle.properties` accordingly, if necessary.

## Release

- [ ] Change `version`, `platformVersion`, and `vintageVersion` in `gradle.properties` to the versions about to be released
- [ ] Change release date in Release Notes
- [ ] Change release date in `README.MD`
- [ ] Commit with message "Release ${VERSION}"
- [ ] Execute `./gradlew --no-build-cache clean build publish`
- [ ] Sanity check the actual contents of the generated Maven POMs
- [ ] Update [junit5-samples](https://github.com/junit-team/junit5-samples) to use released version and create a branch for the released version (e.g. `r5.0.0-M1`)
  - The branch must be the same as for the `junit5` repo; otherwise, links in the User Guide will be broken.
  - Run `build-all-samples.jsh` to ensure there's no error reported.
  - Update the snapshot version in the snapshot-specific build files to match the release that's currently being worked on.
- [ ] Ensure the artifacts in the staging repo can be consumed using Gradle and Maven 
- [ ] Close staging repo on [Nexus](https://oss.sonatype.org/)
- [ ] Release staging repo on [Nexus](https://oss.sonatype.org/)
- [ ] Tag current commit (e.g. `r5.0.0-M1`)
- [ ] Publish Javadoc and User Guide to GitHub pages
  - [ ] [only for pre 5.8] Prepare Git: `git config --global commit.gpgsign false && git config --global user.email $YOUR_EMAIL`
  - [ ] Generate and upload docs
    - For GA releases: `./gradlew --no-build-cache -PreplaceCurrentDocs clean gitPublishPush`
    - For milestones/RCs: `./gradlew --no-build-cache clean gitPublishPush`
  - [ ] [only for pre 5.8] Restore old Git settings: `git config --global commit.gpgsign true && git config --global --unset user.email`
- [ ] Sanity check that the generated PDF for the User Guide is not corrupt
- [ ] Change `version`, `platformVersion`, and `vintageVersion` properties in `gradle.properties` in `master` to new development versions and commit with message "Back to snapshots for further development" or similar
- [ ] Push `master` and all tags to GitHub
- [ ] Edit release description on [GitHub](https://github.com/junit-team/junit5/releases): Link to User Guide and Javadoc for current version
- [ ] Close milestone in [GitHub issues](https://github.com/junit-team/junit5/milestones)
- [ ] Drink some beer until release is on Maven central 🍻
- [ ] Update _"Current Versions"_ section in `index.html` with new versions on branch `gh-pages`
- [ ] Push samples release branch and master, if applicable, to GitHub
- [ ] Tweet about the new release from junitteam