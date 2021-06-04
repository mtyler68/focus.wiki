# Pact Broker
Focus integrates with Pact Broker and provides for importing, exporting, and synchronizing producers and consumers as applications. The integration also automatically tracks versions, tags, and integration status. Focus can present a more comprehensive view of the "can-i-deploy" feature of Pact Broker.

# GIT
Focus can import and export property files in various formats directly from GIT (in addition to direct import and export). Focus provides property tracking, change management, and auto-generation of protected credentials.

# Applications
Applications are at the heart of Focus. The scope of an application is defined by the user. For example, it may be a microservice packaged and deployed in a container, several serverless functions along with message queues and caches defined by configuration files, or even a remote third-party API.

Applications can be related to projects, environments, and other applications (as dependencies) at the application level. However, applications can have semantic versions that can also be related to these entities, which provides more accurate tracing.

Applications can be imported from Pact Broker from existing producers and consumers. Pact Broker tags and version details can be synchronized with Focus applications and used to generate BOMs.

Applications can also be linked to existing Pact Broker applications.

Applications can also be exported to Pact Broker. This makes it easy to specify third-party applications in Focus and track integrations using Pact Broker.

Applications can have dependencies on other applications that are marked by a specific version.

Versions# 
Versions are associated with applications. Versions represent a "build" of an application that is intended for deployment into an environment. It is the version that creates the mapping between an application and an environment and represents the status.

Versions can be associated with Pact Broker versions. Pact Broker versions are typically GIT hash values, so an application's version may be semantically represented.

A version contains the following properties:
* Version Tag
* Application



