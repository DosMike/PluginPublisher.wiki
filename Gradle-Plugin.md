# PluginPublisher As Gradle Plugin

Add the following to your `build.gradle`

```groovy
buildscript {
  repositories {
    maven { url "https://jitpack.io" }
  }
  dependencies {
    classpath 'com.github.dosmike:pluginpublisher:development-SNAPSHOT'
  }
}
apply plugin: de.dosmike.sponge.pluginpublisher.gradle.PluginPublisherPlugin
```

There are four and a half tasks for you:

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