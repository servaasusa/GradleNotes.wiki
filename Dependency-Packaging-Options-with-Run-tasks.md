```
plugins {
    id 'java'
    id 'application'
}

repositories {
    jcenter()
}

dependencies {
    // Runtime
    implementation 'org.apache.commons:commons-math3:3.6.1'
    implementation 'com.google.guava:guava:29.0-jre'

    // Test
    testImplementation 'junit:junit:4.13'
}

mainClassName = 'edu.demo.App'

application {
    mainClassName = "$mainClassName"
}

jar {
    manifest {
        attributes(
                'Main-Class': "$mainClassName"
        )
    }
}

task shadedJar(type: Jar) {
    group = "build"
    description = "Jar with runtime dependencies"

    manifest {
        attributes 'Main-Class': "$mainClassName"
    }
    archiveName "app-with-rt-deps"

    from { 
        configurations.runtimeClasspath.collect { it.isDirectory() ? it : zipTree(it) } 
        // https://stackoverflow.com/questions/4871656/using-gradle-to-build-a-jar-with-dependencies
    }
    with jar
}

task runShadedJar(type: JavaExec) {
    dependsOn('clean', 'shadedJar')
    group = "application"
    description = "Runs shaded application jar"
    main = "-jar"
    println "running jar " + jar.archiveFile.get()
    args shadedJar.archiveFile.get()
}

task rtDepsOnlyJar(type: Jar) {
    group = "build"
    description = "Jars up runtime dependencies as a single jar"
    archiveName "rt-deps-only"
    from { 
        configurations.runtimeClasspath.collect { it.isDirectory() ? it : zipTree(it) } 
    }
}

task runWithDepsJar(type: JavaExec) {
    dependsOn('clean', 'jar', 'rtDepsOnlyJar')
    group = "application"
    description = "Runs application + dependencies jar"
    classpath rtDepsOnlyJar.archiveFile.get(), jar.archiveFile.get()
    main "$mainClassName"
}
```