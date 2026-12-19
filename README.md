plugins {
    id 'fabric-loom' version '1.9-SNAPSHOT'
}

version = '1.3.0'
group = 'com.oceanboat'
base { archivesName = 'OceanBoat-fabric-1.21.1' }

repositories { mavenCentral() }

dependencies {
    minecraft 'com.mojang:minecraft:1.21.1'
    mappings loom.officialMojangMappings()
    modImplementation 'net.fabricmc:fabric-loader:0.16.9'
}

sourceSets {
    main {
        java {
            srcDirs = ['.']
            include '**/*.java'
        }
        resources {
            srcDirs = ['.']
            include 'fabric.mod.json', 'oceanboat.mixins.json'
        }
    }
}

processResources {
    inputs.property 'version', project.version
    filesMatching('fabric.mod.json') {
        expand 'version': project.version
    }
}

tasks.withType(JavaCompile).configureEach {
    options.release = 21
}

java {
    sourceCompatibility = JavaVersion.VERSION_21
    targetCompatibility = JavaVersion.VERSION_21
}
