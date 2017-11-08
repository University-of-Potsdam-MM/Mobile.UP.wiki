# Was macht die RWTH Aachen?

aus [Shibboleth & OAuth2 für die Autorisierung von Apps](https://www.dfn.de/fileadmin/3Beratung/Betriebstagungen/bt60/1-aai_Marius_Politze-App.pdf) und [Authentifizierungs- und Autorisierungsschnittstelle für (mobile) Geräte als Komponente des RWTH-IdMs](https://www.zki.de/fileadmin/zki/Arbeitskreise/VD/Protokolle/2015-10-01/Authentifizierungs-_und_Autorisierungsschnittstelle_fuer__mobile__Geraete_als_Komponente_des_RWTH-IdMs.pdf): RWTH Aachen verwendet Shibboleth.

Eine gute Übersicht über bestehende Systeme und Einsatzmöglichkeiten bietet [Sicherheit für Web-Anwendungen mit SAML2 und OAuth2](https://www.hochschulverwaltung.de/tagung/2017/folien/82_IdM-und-FIdM.pdf). Dort wird auch auf das [OpenID-Connect-Plugin (kurz OIDC) für Shibboleth](https://github.com/uchicago/shibboleth-oidc) hingewiesen. Das Plugin setzt intern auf MITREid Connect, das auch weiter unten aufgelistet ist.

# Selber bauen

[Diese Übersicht](https://oauth.net/code/) bietet Server-Bibliotheken und -Produkte in den folgenden Sprachen:
 * Java
 * PHP
 * Python
 * NodeJS
 * Ruby
 * .NET
 * Erlang
 * Go
 * C

## Bestehende Server

Zertifizierte Anbieter finden sich [hier](https://openid.net/certification/).


 * [OAuth2 using IITB LDAP](https://gymkhana.iitb.ac.in/sso/)
 * [OAuth2 using WSO2 Identity Server](http://wso2.com/library/articles/2014/02/securing-your-web-service-with-oauth2-using-wso2-identity-server-1/)
 * [Tyk Open Source API Gateway](https://tyk.io/docs/tyk-identity-broker/social-examples/generate-an-oauth-token-using-ldap/)
 * [ForgeRock OpenAM und OAuth2](https://www.forgerock.com/blog/oauth2/)
 * [node-oauth20-provider](https://github.com/t1msh/node-oauth20-provider)

### Engere Auswahl

 * [MITREid Connect als Java WebApp](https://github.com/mitreid-connect/OpenID-Connect-Java-Spring-Server/wiki), für LDAP siehe [hier](https://github.com/mitreid-connect/ldap-openid-connect-server)
 * [OAuth Authorization as a Service](https://github.com/OAuth-Apis/apis)
 * [gluu "The only fully supported Shibboleth (SAML) & OAuth2 server"](https://github.com/GluuFederation)

## Java-Bibliotheken

 * [Apache Oltu](http://oltu.apache.org/)
 * [Spring Security OAuth](https://projects.spring.io/spring-security-oauth/)
 * [Restlet](https://restlet.com/open-source/documentation/user-guide/2.3/extensions/oauth)
 * [Apache CXF](http://cxf.apache.org/docs/jax-rs-oauth2.html)
 * [Tokens](https://github.com/zalando/tokens)
 * [light-oauth2](https://github.com/networknt/light-oauth2)

Heise hat vor kurzem den Artikel [Nutzer-Authentifizierung in Microservice-Umgebungen](https://m.heise.de/developer/artikel/Nutzer-Authentifizierung-in-Microservice-Umgebungen-3651632.html?seite=all) veröffentlicht.