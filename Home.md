Gradle lessons learned
```
tasks.withType(Tar).configureEach {
    enabled = false
}

taskX.dependsOn taskY
taskY.mustRunAfter taskX
taskZ.shouldRunAfter taskX

taskA.onlyIf { !project.hasProperty('skipHello') }


task hangingTask() {
    doLast {
        Thread.sleep(100000)
    }
    timeout = Duration.ofMillis(500)
}

task dlRuntimeDeps(type: Copy) {
    group = "build"
    description = "Downloads all runtime dependency jars to runtime folder"
    from sourceSets.main.runtimeClasspath
    into "$buildDir/runtime/"
}

Deploy a jar downloaded from MavenCentral to your Nexus (requires server be setup in .m2/settings.xml)
mvn org.apache.maven.plugins:maven-deploy-plugin:3.0.0-M1:deploy-file -Dfile="" -DrepositoryId=<server name from settings.xml> -Durl=""


```
