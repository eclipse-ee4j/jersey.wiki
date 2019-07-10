Goal: Use existing Jenkins job to publish project artifacts to OSSRH.

### Prerequisites

It is essential before release to check that Travis CI builds are passed OK (with tests). After that check public issues tracker to verify all issues and/or PRs labeled with the current release version are closed/resolved.

### Release Job

Release job is located at Release Jenkins' tab (or All view). It consumes 5 parameters: 

* **RELEASE_VERSION** (_string_) put release version here - like 2.29
* **NEXT_VERSION** (_string_) new development version - with SNAPSHOT - to be put in next (after release) pom.xml files like 2.30-SNAPSHOT
* **BRANCH** (_drop down_) -  branch from which release is being done. Usually master but for some reason may be any other
* **DRY_RUN** (_checkbox_) - if checked - nothing is comited/published, after build all changes are rolled back
* **OVERWRITE** (_checkbox_) - if checked - overwrites existing GitHub tags and branches (valid for open staging repositories as well)

### Job's Execution 

Job runs with reduced output, so the log is almost empty. It takes approximately 1 hour for the job's run to finish. 
When finished (and if no DRY_RUN is checked) the job does few things:
* Git: 
   - Creates a branch which is named as <RELEASE_VERSION>-BRANCH,
   - Creates a tag which is named as <RELEASE_VERSION>,
   - pom files in the <RELEASE_VERSION>-BRANCH are increased to the version from NEXT_VERSION
* Maven staging:
   - publishes artifacts to related staging
   - staging gets closed (not released to central) after job is over  
  
### Post release actions

After build artifacts are in Maven's staging (not in Central), so there are few things which are required to be completed before releasing to Central:
- The most important part is to publish bom/pom.xml to staging (afterwards) to central. There is a job for this which is called **Jersey-bom_release**. It consumes only one parameter presuming the main release job was finished OK. The parameter is **VERSION** which shall be exactly the same as **RELEASE_VERSION** from the **Jersey_release_pipeline** job.
- the second thing to do is to publish bundles besides released artifacts. There are two jobs for that **Jersey-apidocs_bundle_release** and **Jersey-examples_bundle_release**. Both accept only one VERSION parameter similarly to the **Jersey-bom_release** job. One job shall be run after another. Order of jobs' runs is not important. 

After those steps are accomplished everything - Jersey artifacts, bom/pom.xml, bundles are in Maven staging.  

### Moving to Central

As soon as every published artifact is ready to be promoted to central we can proceed with final steps to move everything to Central. First thing is to find out what to publish. Run **list-closed-stagings** job and take a look into its archived artifact which is called **closed_stagings.txt**. It is a text file which contains only Jersey's stagings ready to be promoted to Central. 
When this is identified, run job **release-staging-to-central**. This requires two parameters (which shall be taken from **closed_stagings.txt** file):
- STAGING_REPO_ID - id of repository to be promoted
- STAGING_DESC - description of repository to be promoted
There is one important thing about that job. It shall not be run for bom/pom.xml separately. It shall be only run for main Jersey release and bundles (3 runs in total) the 4th repository for bom/pom.xml will be promoted automatically with the main release. 
Please note, that after jobs are finished (OK) there is some delay (usually for 1 - 1.5 hours) for artifacts and bundles to appear in Central. So, just wait, do not re-run job because it will cause failures of the job itself (promoted artifacts wont be affected). 

### Summary

After all of those steps are successfully done the Jersey's release can be counted as done. Take a look into Central http://central.maven.org/maven2/org/glassfish/jersey/ to check if everything is on the place (after described delay). Shall be visible and ready to use by community.  
 