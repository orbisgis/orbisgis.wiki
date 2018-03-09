Steps to publish a new release on maven central.

## Create an account on maven central
Sign Up on https://issues.sonatype.org
## Create a GPG signature

http://central.sonatype.org/pages/working-with-pgp-signatures.html

## Create a JIRA ticket
Create a ticket with Project of Support - Open Source Project Repository Hosting and Issue Type of New Project in the OSSRH JIRA.

Fill the page with the following information:

 - groupId: 	org.orbisgis
 - Project URL: http://www.orbisgis.org
 - SCM URL: 	http://github.com/irstv/orbisgis
 - Nexus Username: The JIRA Username you just signed up, one or more
 - Already Sync To Central: Yes
 - Description: Please give me write access already existing group org.orbisgis

After the ticket is created, JIRA will prepare Maven repositories for you. JIRA will update the ticket and set it as _resolved_ once it’s done. Normally it takes less than 2 business days.

## Publish release version when tag is not created
Checkout snapshot master branch
```bsh
git checkout irstv/jdelaunay --no-track -b prepare_release
mvn release:clean
mvn release:prepare -DpushChanges=false
What is the release version for "jdelaunay"? (org.orbisgis:jdelaunay) 0.5.3: 0.5.3
What is SCM release tag or label for "jdelaunay"? (org.orbisgis:jdelaunay) jdelaunay-0.5.3: : v0.5.3
What is the new development version for "jdelaunay"? (org.orbisgis:jdelaunay) 0.5.4-SNAPSHOT: 0.5.4-SNAPSHOT
GPG Passphase: ***************
```

Then you have to push the current branch to your repository then create a Pull Request. Next step can only be done if the Pull Request is merged.

```bash
git fetch --all -p
git push nicolas-f prepare_release:prepare_release --tags
mvn release:perform
```
## Publish release version when tag is already created

```bash
mvn release:perform -Dtag=v0.5.3 -DconnectionUrl=scm:git:https://github.com/irstv/jdelaunay.git
```

## Stage release
Login to:
https://oss.sonatype.org

Then go to **Staging repositories**

Find orgorbisgis Repository.

Check Java version and if there is javadoc and sources. Then click on **Close** button. When close is done. Click on **Release** button.

## Release on nexus.orbisgis.org

Configure ~/.m2/settings.xml with nexus account

Launch
```bsh
mvn clean source:jar install deploy -P orbisgis-release
```