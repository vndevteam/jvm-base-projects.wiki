## Configure for the single module

* Module: kotlin-web-spring-boot-3
* JDK: 17.0.9

**.circleci/config.yml:**
```yml
version: 2.1
orbs:
  gradle: circleci/gradle@3.0.0

executors:
  custom-executor:
    docker:
      - image: cimg/openjdk:<<parameters.tag>>
    parameters:
      tag:
        type: string
        default: "17.0"

workflows:
  checkout-build-test:
    jobs:
      - gradle/test:
          app_src_directory: kotlin-web-spring-boot-3/
          reports_path: build/reports/
          test_results_path: build/test-results/
          executor:
            name: "custom-executor"
            tag: "17.0.9"
```

## Configure for a Monorepo (a single repository for multiple modules)

### Refer to:
* [Dynamic Configuration](https://circleci.com/docs/dynamic-config/)
* [Using dynamic configuration](https://circleci.com/docs/using-dynamic-configuration/#a-basic-example)
* [Mastering MonoRepos with CircleCI’s new Dynamic Config](https://medium.com/nerd-for-tech/mastering-monorepos-with-circlecis-new-dynamic-config-2e187fe7934c)

## Common References

* [CircleCI Documentation](https://circleci.com/docs/)
