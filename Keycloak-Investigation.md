# Keycloak Investigation
This investigation is based on Keycloak. An updated framework (Keycloak.X - Quarkus-based) is on their roadmap and cites a faster startup time and lower memory footprint (see [blog post from 12/2020](https://www.keycloak.org/2020/12/first-keycloak-x-release.adoc)). 

## Keycloak glossary
- Realm - a tenant definition which a set of users are grouped to
- Role - permissions scope - can be user or client
- Client - entity (app) using Keycloak for user authentication
- [Full Glossary](https://www.keycloak.org/docs/latest/server_admin/index.html#core-concepts-and-terms)

## Keycloak Capabilities
### Supported Auth types
- SAML 2.0/OpenID Connect  (an extension to OAuth 2.0)

### Features 
- SSO / Single-signoff
- Role definition
- Account management for users
- [... full list](https://www.keycloak.org/docs/latest/server_admin/index.html#features)

## Integrating w/Keycloak
### App-side integration:
- [Keycloak provided Adapters (SDKs)](https://www.keycloak.org/docs/latest/securing_apps/index.html#_oidc)

## Customizing Keycloak
### Open-source
- Can modify and use for commercial-use (Apache License 2.0) see [explanation](https://tldrlegal.com/license/apache-license-2.0-(apache-2.0))
- [Github repo](https://github.com/keycloak/keycloak)                                                       

## Keycloak POC
- For my POC, I will integrate a local Spring Boot App against a local Keycloak server running in a container. Getting the Keycloak server up is documented in their [tutorial](https://www.keycloak.org/getting-started/getting-started-docker).

### Keycloak initial setup
- Create a realm (tenant)
- Create a user and an initial password
- Create a new role and assign it to the user (to be used for endpoint/role config)

### Spring boot setup
- Import client adapter ([keycloak-spring-boot-starter](https://mvnrepository.com/artifact/org.keycloak/keycloak-spring-boot-starter)
- Add configuration to application.properties
- References - [Keycloak reference](https://www.keycloak.org/docs/latest/securing_apps/index.html#_spring_boot_adapter) / [Baeldung](https://www.baeldung.com/spring-boot-keycloak)

### Complexities
-  Re-logging in requires revoking the user session and opening a new  incognito browser.

### POC Todos
- Troubleshoot route restriction (assuming the the role isn't being picked up
- Session checks for service actions

## Research Todos
- Login as this user functionality
- Importing existing users
- Custom login page - [Example](https://github.com/InseeFrLab/keycloakify)
- i18n support
- Extra meta data for realms