# Overview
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

### Open-source
- Can modify and use for commercial-use (Apache License 2.0) see [explanation](https://tldrlegal.com/license/apache-license-2.0-(apache-2.0))
- [Github repo](https://github.com/keycloak/keycloak)

## Integrating w/Keycloak
### App-side integration:
- [Keycloak provided Adapters (SDKs)](https://www.keycloak.org/docs/latest/securing_apps/index.html#_oidc)
                                                       
### Keycloak initial setup example
- Create a realm (tenant)
- Create a user and an initial password
- Create a new role and assign it to the user (to be used for endpoint/role config)

# POC
## Current State
- Spring Boot service with endpoint secured by running against a containerized Keycloak service instance
- Custom User Storage SPI and User Storage SPI Factory to be used looking up users in an external data source (currently using a .properties file). This is deployed w/Keycloak, but is maintained here for source mgmt. 

### Spring boot setup
- Import client adapter ([keycloak-spring-boot-starter](https://mvnrepository.com/artifact/org.keycloak/keycloak-spring-boot-starter))
- Add configuration to application.properties
- References - [Keycloak reference](https://www.keycloak.org/docs/latest/securing_apps/index.html#_spring_boot_adapter) / [Baeldung](https://www.baeldung.com/spring-boot-keycloak)

### Complexities
-  Re-logging in requires revoking the user session and opening a new  incognito browser.

## User Storage SPI (reading users from external data sources)
### Provider Capabilities
- For Keycloak to use a custom user storage SPI you must implement the applicable interfaces [Full list](https://wjw465150.gitbooks.io/keycloak-documentation/content/server_development/topics/user-storage/provider-capability-interfaces.html)
- POC demonstrating User Lookup from external config file:
   - Create custom User Storage Provider - implementing interfaces:
       - UserLookupProvider (must implement to perform lookup) 
       - UserQueryProvider (to see users in the Keycloak Admin console)
       - CredentialInputValidator (credentials validation)
       - CredentialInputUpdater (don't allow changes to Keycloak passwords from Admin console)
   - Create custom User Storage Provider Factory
      - Load configuration and create instance of custom User Storage Provider
   - Add custom SPI config to Keycloak config xml (ex. standalone.xml || domain.xml)
   - Declare USP Factory config to Keycloak ```META-INF/services/<package_path>.<classname>```
   - Export .jar of USP and USP factory and include in the ```deploy/``` directory

### POC Todos
- Use an external db for User SPI
- Troubleshoot route restriction (assuming the the role isn't being picked up)
- Session checks for service actions

## Research Todos
- Look into [CORS example](https://github.com/keycloak/keycloak/tree/master/examples/cors)
- Login as this user functionality
- Importing existing users
- Custom login page - [Example](https://github.com/InseeFrLab/keycloakify)
- i18n support
- Extra meta data for realms