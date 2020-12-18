# PluginPublisher As Gradle Plugin

### Get it through the [Gradle Plugin Repsoitory](https://plugins.gradle.org/plugin/com.github.dosmike.PluginPublisher)
Using Plugin DSL
```groovy
plugins {
  id "com.github.dosmike.PluginPublisher" version "1.2.0"
}
```
Using legacy plugin application
```groovy
buildscript {
  repositories {
    maven { url "https://plugins.gradle.org/m2/" }
  }
  dependencies {
    classpath "gradle.plugin.com.github.dosmike:PluginPublisher:1.2.0"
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
  apiKey       = System.getenv('token')
  gitSlug      = 'Dev/Project'
  commitish    = 'master' //default
  versionTag   = project.version
  versionName  = "Release Build ${project.version}"
  uploadAssets = jar.outputs.files
  messageBody  = 'This is the release description for github'
}
task uploadToOre(type: de.dosmike.sponge.pluginpublisher.gradle.PublishToOreTask) {
  apiKey      = System.getenv('token')
  projectId   = pluginid
  channel     = 'Release' //default
  uploadAsset = jar.outputs.files
  messageBody = 'This is the release description for ore'
}
task fetchOreProject(type: de.dosmike.sponge.pluginpublisher.gradle.FetchOreProjectTask) {
  apiKey      = System.getenv('token')
  projectId   = pluginid
  projectData; //output
}
task notifyDiscordChannel(type: de.dosmike.sponge.pluginpublisher.gradle.NotifyDiscordTask) {
  webHookUrl    = System.getenv('webHookUrl')
  messageHeader = 'Header Line' //is optional
  messageBody   = 'This is published in channel 1'
}
task notifyDiscordChannelWithBot(type: de.dosmike.sponge.pluginpublisher.gradle.NotifyDiscordBotTask) {
  apiKey = System.getenv('token')
  guildId = '697133248467173467'
  channelId = '697711913001287700'
  messageHeader = 'Header Line' //is optional
  messageBody = 'This is published in channel 2'
  finalizedBy(TerminateDiscordBot) // should be added to the last NotifyDiscordBotTask
}
```