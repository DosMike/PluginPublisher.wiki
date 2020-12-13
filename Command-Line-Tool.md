# PluginPublisher as command line tool

The jar artifact can be used as command line tool. For usage information call `java -jar PluginPublisher.jar --help`.  
Please note, that with this variant, you have to move your api keys into environment variables and pass the name of
these to the application. If you're using discord integration through the command line interface, please keep in mind
that only one, WebHooks or Bot API will be accepted.

**Full exmaple:**

`
java -jar PluginPublisher.jar --gk gitApiKey --gs DosMike/VillagerShops --gc master --gt 2.4 --gn "Release Build 2.4" --ga VillagerShops-2.4.zip --ok oreApiKey --op vshop --oc Release --oa VillagerShops-2.4.jar --dk discordApiKey --ds 342942444288999435 --dc 352760019873169408 --dh "@VillagerShops Version 2.4 released on Ore and GitHub" --desc ReleaseNotes-2.4.md
`  
This example should run fully automatic.

**Minimal example:**

`
java -jar PluginPublisher.jar --gk gitApiKey --gs DosMike/VillagerShops --gt 2.4 --ok oreApiKey --op vshop --oa VillagerShops-2.4.jar --dw webHookUrl
`  
This example will require user input because --desc was not specified. A new window will open with a small text input
area. If you cancel the input nothing will happen.

**You can also go full circle and use it as shell application in your gradle script:**

```groovy
task zPublish(type: Exec, group: '_Plugin', dependsOn: uberJar) {
  file('..\\PluginPublisher\\.apikeys').readLines().each() {
    def (key, value) = it.tokenize('=')
    environment key, value
  }
  def spp_git_slug = 'DosMike/VillagerShops'
  def spp_discord_mention = '<@&644225680833249320>'
  def spp_discord_header = "${spp_discord_mention} Version ${version} released on Ore and GitHub"
  def outputFile = "build\\libs\\${jar.archiveName}"
  commandLine 'java', '-jar', '..\\PluginPublisher\\PluginPublisher.jar',
          '--gk', 'gitkey', '--ok', 'orekey', '--dw', 'discordHook',
          '--gs', spp_git_slug, '--gt', version, '--gn', "Release Build ${version}", '--ga', outputFile,
          '--op', pluginid, '--oa', outputFile,
          '--dh', spp_discord_header
}
```