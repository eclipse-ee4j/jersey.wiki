Goal: Create a Jenkins job to publish project artifacts to OSSRH.

## Jenkins Environment Setup

It is not possible to directly setup Jenkins environment on jenkins.eclipse.org so most of the steps are done via requests in Eclipse Bugzilla.

Common requests for each EE4J project:

    Jenkins CI for given project
    List of Jenkins plugins you need
    GitHub repository access with write permissions (ssh, keys, ssh-agent)
    OSSRH space for project and access permissions
    GPG plugin setup

## Eclipse Request

### New bug in Bugzilla:

    Classification: Eclipse Foundation - Community bugs
    Product: Community - Eclipse.org community services
    Component: CI-Jenkins
    Description: Your request (what should be installed or configured)

It is convenient use this shortcut: https://bugs.eclipse.org/bugs/enter_bug.cgi?product=Community

It is a good practice to put all the requests in a single bug to reduce bureaucracy as much as possible.

# Release Job
## Job Execution Environment

Jenkins job needs specific settings to get access to Java and Maven:

 `def   MVN_HOME='/opt/tools/apache-maven/latest'`
    `def   HELP_PLUGIN='org.apache.maven.plugins:maven-help-plugin:2.1.1'`
    `def   TARGET = 'deploy'`
    `def   RELEASE_VERSION=''`
    `def   NEXT_VERSION=''`
    `def   RELEASE_TAG=''`
    `def   OVERWRITE='false'`
    `def   LOGIN='jerseyrobot'`
    `def   PASSWORD=''`
    `def   REPO='github.com/eclipse-ee4j/jersey.git'`
### Input Parameters

    **RELEASE_BRANCH**: Name of GitHub project branch to release. The most common value is master, but any other existing branch name may be used.

    **DRY_RUN**: Do not publish artifacts. This checkbox skips maven deploy target and will not push tag and branch to GitHub.
 
## Release job stages
### Fetch from git
`git "https://${REPO}"`
### Prepare environment
` //# Check whether top level pom.xml contains SNAPSHOT version`
    `if (!sh(returnStdout: true, script: "grep '<version>' pom.xml | grep 'SNAPSHOT'")?.trim()){`
      `error ('-[ Missing SNAPSHOT version in POM! ]-------------------------------------------')`
    `}`

    `//# Compute release versions`
    `def SNAPSHOT_VERSION=sh(returnStdout: true, script: "${MVN_HOME}/bin/mvn -B ${HELP_PLUGIN}:evaluate -Dexpression=project.version 2> /dev/null | grep -E '^[0-9]+(.[0-9]+)+-SNAPSHOT\$'").trim()`

    `if (!SNAPSHOT_VERSION?.trim()) {`
        `error('-[ Missing required snapshot version number! ]----------------------------------')`
    `} else {`
        `def versionTokens = SNAPSHOT_VERSION.split('-')`
        `RELEASE_VERSION = versionTokens[0]`
    `}`
  
  `def (MAJOR_VERSION, MINOR_VERSION) = RELEASE_VERSION.tokenize('.')  `
  `def NEXT_MINOR_VERSION=(MINOR_VERSION as Integer) + 1`
  `NEXT_VERSION=MAJOR_VERSION+'.'+NEXT_MINOR_VERSION+'-SNAPSHOT'`
  `RELEASE_TAG=RELEASE_VERSION+'-RELEASE'`
  
  `echo "Current version: ${SNAPSHOT_VERSION}"`
  `echo "Release version: ${RELEASE_VERSION}"`
  `echo "Next version:    ${NEXT_VERSION}"`
  `echo "Release tag:     ${RELEASE_TAG}"`
  
  `if (!SNAPSHOT_VERSION?.trim() || !RELEASE_VERSION?.trim() || !NEXT_VERSION?.trim()) {`
    `error '-[ Missing required version numbers! ]------------------------------------------'`
  `}`
  
  `if (DRY_RUN == 'true') {`
    `echo '-[ Dry run turned on ]----------------------------------------------------------'  `
    `TARGET = 'install'  `
  `}`
### Prepare branch
`echo '-[ Prepare branch ]-------------------------------------------------------------'`
       `def GIT_ORIGIN=sh(returnStdout: true, script: "git remote").trim()`
       `def BRANCH_CHECK = sh(returnStdout: true, script: "git branch -r").trim().contains(GIT_ORIGIN+'/'+RELEASE_VERSION)`
       
     `if (BRANCH_CHECK) {`
        `if ( OVERWRITE == 'true' ) {`
          `echo "${GIT_ORIGIN}/${RELEASE_VERSION} branch already exists, deleting"`
          `sh 'git push --delete ${GIT_ORIGIN} ${RELEASE_VERSION} && true'`
        `} else {`
          `error "${GIT_ORIGIN}/${RELEASE_VERSION} branch already exists"`
        `}`
      `}`
     `echo '-[ Swiching to release branch ]-------------------------------------------------'`
     `sh """`
     `git checkout ${RELEASE_BRANCH} && true`
     `git reset --hard ${GIT_ORIGIN}/${RELEASE_BRANCH} && true`
     `# Always delete local branch if exists`
     `git branch --delete ${RELEASE_VERSION} && true`
     `git checkout -b ${RELEASE_VERSION}`
     `"""`
      `echo '-[ Release tag cleanup ]--------------------------------------------------------'`
      `def TAG_CHECK = sh(returnStdout: true, script: "git tag").trim().contains(RELEASE_TAG)`
      `if (TAG_CHECK) {`
        `if (OVERWRITE == 'true' ) {`
         `echo "${RELEASE_TAG} tag already exists, deleting"`
         `sh "git push --delete origin ${RELEASE_TAG} && true"`
        `} else {`
         `error "${RELEASE_TAG} tag already exists"`
        `}`
        `//# Always delete local tag if exists`
        `sh """`
            `git tag --delete ${RELEASE_TAG} && true`
            `"""`
      `}`
### Build Jersey
`echo env.JAVA_HOME`
     `echo '-[ Run maven release ]---------------------------------------------------------'`
     `echo '-[ Set Release version ]-------------------------------------------------------'`
     `sh """`
        `${MVN_HOME}/bin/mvn -q versions:set -DremoveSnapshot`
        `${MVN_HOME}/bin/mvn -q versions:commit`
     `"""`
     `echo '-[ Run release build ]---------------------------------------------------------'`
     `sh "${MVN_HOME}/bin/mvn -q -U -C ${TARGET} -DskipTests"`
### Prepare release
`echo '-[ Configure git user ]--------------------------------------------------------'`
     `sh 'git config --local user.email "jerseyrobot@java.net"'`
     `sh 'git config --local user.name "jerseyrobot"'`
     `echo '-[ Perform release commit to git ]---------------------------------------------'`
     `sh "git commit -a -m ${RELEASE_VERSION}"`
     `sh "git tag -m ${RELEASE_TAG} -a ${RELEASE_TAG}"`
     `echo '-[ Set next snapshot version ]-------------------------------------------------'`
     `sh "${MVN_HOME}/bin/mvn -q versions:set -DnextSnapshot"`
     `sh "${MVN_HOME}/bin/mvn -q versions:commit"`
     `echo '-[ Perform commit to git ]-----------------------------------------------------'`
     `sh "git commit -a -m ${NEXT_VERSION}"`
### Publish release
`if (DRY_RUN == 'true') {`
       `echo '-[ Prepared branch ]----------------------------------------------------------'`
       `sh "git branch --list ${RELEASE_VERSION}"`
       `echo '-[ Prepared tag ]-------------------------------------------------------------'`
       `sh "git tag --list ${RELEASE_TAG}"`
       `echo '-[ Prepared commits ]---------------------------------------------------------'`
       `sh 'git log -n 5'`
       `sh "git push https://${LOGIN}:${PASSWORD}@${REPO} ${RELEASE_VERSION} --dry-run"`
       `return`
     `}`
     `sh "git push https://${LOGIN}:${PASSWORD}@${REPO} ${RELEASE_VERSION} --follow-tags"`

## Links
to view both links it is required to have Eclipse.org account and be logged into that account.

[Pipeline release job (groovy syntax)](https://jenkins.eclipse.org/jersey/job/Jersey_release_pipeline/)
[Sequential release job (SH syntax)](https://jenkins.eclipse.org/jersey/job/Jersey_release/)
