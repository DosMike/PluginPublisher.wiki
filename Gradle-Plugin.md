# PluginPublisher As Gradle Plugin

### Get it through the [Gradle Plugin Repsoitory](https://plugins.gradle.org/plugin/com.github.dosmike.PluginPublisher)
Using Plugin DSL
```groovy
plugins {
  id "com.github.dosmike.PluginPublisher" version "1.1.0"
}
```
Using legacy plugin application
```groovy
buildscript {
  repositories {
    maven { url "https://plugins.gradle.org/m2/" }
  }
  dependencies {
    classpath "gradle.plugin.com.github.dosmike:PluginPublisher:1.1.0"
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
  configuration.apiKey = System.getenv('token')
  configuration.slug = 'Dev/Project'
  configuration.commitish = 'master' //default
  configuration.tag = project.version
  configuration.tagFull = "Release Build ${project.version}"
  configuration.assets = jar.outputs.files
  configuration.description = 'This is the release description for github'
}
task uploadToOre(type: de.dosmike.sponge.pluginpublisher.gradle.PublishToOreTask) {
  configuration.apiKey = System.getenv('token')
  configuration.project = pluginid
  configuration.channel = 'Release' //default
  configuration.asset = jar.outputs.files
  configuration.description = 'This is the release description for ore'
}
task notifyDiscordChannel(type: de.dosmike.sponge.pluginpublisher.gradle.NotifyDiscordTask) {
  configuration.webHook = System.getenv('webHookUrl')
  configuration.header = 'Header Line' //is optional
  configuration.description = 'This is published in channel 1'
}
task notifyDiscordChannelWithBot(type: de.dosmike.sponge.pluginpublisher.gradle.NotifyDiscordBotTask) {
  configuration.apiKey = System.getenv('token')
  configuration.server = '697133248467173467'
  configuration.channel = '697711913001287700'
  configuration.header = 'Header Line' //is optional
  configuration.description = 'This is published in channel 2'
  finalizedBy(TerminateDiscordBot) // should be added to the last NotifyDiscordBotTask
}
```