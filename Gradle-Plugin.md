# PluginPublisher As Gradle Plugin

### Get it through the [Gradle Plugin Repsoitory](https://plugins.gradle.org/plugin/com.github.dosmike.PluginPublisher)
Using Plugin DSL
```groovy
plugins {
  id "com.github.dosmike.PluginPublisher" version "1.2.1"
}
```
Using legacy plugin application
```groovy
buildscript {
  repositories {
    maven { url "https://plugins.gradle.org/m2/" }
  }
  dependencies {
    classpath "gradle.plugin.com.github.dosmike:PluginPublisher:1.2.1"
  }
}
apply plugin: "com.github.dosmike.PluginPublisher"
```

### Or from this repository though jitpack

```groovy
buildscript {
  repositories {
    maven { url "https://jitpack.io" }
  }
  dependencies {
    classpath 'com.github.dosmike:pluginpublisher:master-SNAPSHOT'
  }
}
apply plugin: de.dosmike.sponge.pluginpublisher.gradle.PluginPublisherPlugin
```

### There are four and a half tasks for you:

**Remeber that API Tokens and WebHook URL should be treated like passwords. So keep them out of your build script.**

```groovy
task uploadToGitHub(type: de.dosmike.sponge.pluginpublisher.gradle.PublishToGitTask) {
  apiKey        = System.getenv('token')
  gitSlug       = 'Dev/Project'
  commitish     = 'master' //default
  versionTag    = project.version
  versionName   = "Release Build ${project.version}"
  uploadAssets  = jar.outputs.files
  messageBody   = 'This is the release description for github'
}
task uploadToOre(type: de.dosmike.sponge.pluginpublisher.gradle.PublishToOreTask) {
  apiKey        = System.getenv('token')
  projectId     = pluginid
  channel       = 'Release' //default
  uploadAsset   = jar.outputs.files
  messageBody   = 'This is the release description for ore'
}
task fetchOreProject(type: de.dosmike.sponge.pluginpublisher.gradle.FetchOreProjectTask) {
  apiKey        = System.getenv('token')
  projectId     = pluginid
  projectData;  //output
}
task notifyDiscordChannel(type: de.dosmike.sponge.pluginpublisher.gradle.NotifyDiscordTask) {
  webHookUrl    = System.getenv('webHookUrl')
  messageHeader = 'Header Line' //is optional
  messageBody   = 'This is published in channel 1'
}
task notifyDiscordChannelWithBot(type: de.dosmike.sponge.pluginpublisher.gradle.NotifyDiscordBotTask) {
  apiKey        = System.getenv('token')
  guildId       = '697133248467173467'
  channelId     = '697711913001287700'
  messageHeader = 'Header Line' //is optional
  messageBody   = 'This is published in channel 2'
  finalizedBy(TerminateDiscordBot) // should be added to the last NotifyDiscordBotTask
}
```

### I don't need no tasks, I want to call functions

Alright, If you don't want to run something as task but invoke it directly, you can use one of the methods in  
`de.dosmike.sponge.pluginpublisher.tasks.TaskFunctors`

Upload tasks that accept files in their configuration require an additional closure, mapping whatever file representation
into an Interable<java.io.File>. An easy and safe way is to use `{ -> project.files(it).files }`

In case you don't know how to pass the Configuration instance, [here's a refresher](http://groovy-lang.org/objectorientation.html#_named_parameters):  
`new ConfigurationClass(property: value, property: value)`