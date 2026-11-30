# jenkins_gitea

# Jenkingusrl/script - to generate plugins file
Jenkins.instance.pluginManager.plugins
    .sort(false) { it.shortName }
    .each {
        println "${it.shortName}:${it.version}"
    }

return null
