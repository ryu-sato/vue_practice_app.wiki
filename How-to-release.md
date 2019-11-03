**FOR DEVELOPER**

# How to release

1. Create PR which merge `master` branch to `stable` branch
    * Open following URL
        * https://github.com/ryu-sato/vue_practice_app/compare/stable...master?expand=1
2. Wait to building docker container image successfully
    * Confirm to finishing GitHub action `Docker Image CI`
        * https://github.com/ryu-sato/vue_practice_app/actions?workflow=Docker+Image+CI
    * Confirm to creating docker container whose tag is same as git hash
        * https://cloud.docker.com/repository/docker/ryu310/vue_practice_app/tags
3. Add new `Release` (and then git tag)
    * Open following URL
        * https://github.com/ryu-sato/vue_practice_app/releases/new
    * Input following columns

        | Name | Value |
        | --- | --- |
        | Tag version | X.Y.Z (follow [semver](https://semver.org/)) |
        | Target | stable |
        | Release title | X.Y.Z |
        | Describe this release | <INPUT FEATURES / IMPROVES / FIXES / SUPPORT> |
4. Wait to deploying docker container to k8s
    * Confirm to finishing GitHub action `Deploy docker container to kubernetes`
        * https://github.com/ryu-sato/vue_practice_app/actions?workflow=Deploy+docker+container+to+kubernetes