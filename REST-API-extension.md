# Definitions:
### BasePath
All endpoints use the base path `/auth/realms/{realm}/userClientAdministration`

e.g. the base path for local Keycloak instance for the realm `company`:
http://localhost:8080/auth/realms/company/userClientAdministration/

### ClientResponse
**Name** | **Schema**
--- | --- 
**adminToken** | string
**clientRep** | [ClientRepresentation](https://www.keycloak.org/docs-api/15.0/rest-api/index.html#_clientrepresentation)


# Resources
## List user clients
```
GET /clients
```
#### Parameters
**Type** | **Name** | **Description** | **Schema**
--- | --- | --- | --- 
**Cookie** | **KEYCLOAK_IDENTITY**<br /> _(required)_ | Keycloak Identity Cookie for authentication | string

#### Responses
**HTTP Code** | **Description** | **Schema**
--- | --- | ---
**default** | success | List<[ClientRepresentation](https://www.keycloak.org/docs-api/15.0/rest-api/index.html#_clientrepresentation)>
**forbidden** | no Identity Cookie was send | - 

#### Produces
- `application/json`

## Request client representation
```
GET /client/{clientId}
```
#### Parameters
**Type** | **Name** | **Description** | **Schema**
--- | --- | --- | --- 
**Cookie** | **KEYCLOAK_IDENTITY**<br />_(required)_ | Keycloak Identity Cookie for authentication | string
**Path** | **clientId**<br />_(required)_ | Client id of the requested client | string

#### Responses
**HTTP Code** | **Description** | **Schema**
--- | --- | ---
**default** | success | [ClientResponse](https://github.com/rwth-acis/keycloak-extensions/wiki/REST-API-extension#ClientResponse)
**forbidden** | no Identity Cookie was send or user not authorized to request the client<br /> _(user not linked to that client)_ | -

#### Produces
- `application/json`

## Create new client
```
POST /create
```
#### Parameters
**Type** | **Name** | **Description** | **Schema**
--- | --- | --- | --- 
**Cookie** | **KEYCLOAK_IDENTITY**<br />_(required)_ | Keycloak Identity Cookie for authentication | string
**Body** | **clientRep**<br />_(required)_ | Representation of the new client with at least the client id given | [ClientRepresentation](https://www.keycloak.org/docs-api/15.0/rest-api/index.html#_clientrepresentation)

#### Responses
**HTTP Code** | **Description** | **Schema**
--- | --- | ---
**default** | success | -
**forbidden** | no Identity Cookie was send | -
**conflict** | the client ID is already in use | { "errorMessage": string }

#### Consumes 
- `application/json`

## Change settings of linked client
```
POST /client/{intClientId}
```
#### Parameters
**Type** | **Name** | **Description** | **Schema**
--- | --- | --- | --- 
**Cookie** | **KEYCLOAK_IDENTITY**<br />_(required)_ | Keycloak Identity Cookie for authentication | string
**Path** | **intClientId**<br />_(required)_ | internal id (not client id!) of the client | string
**Body** | **clientRep**<br />_(required)_ | settings of the client that should be changed | [ClientRepresentation](https://www.keycloak.org/docs-api/15.0/rest-api/index.html#_clientrepresentation)

#### Responses
**HTTP Code** | **Description** | **Schema**
--- | --- | ---
**default** | success | [ClientResponse](https://github.com/rwth-acis/keycloak-extensions/wiki/REST-API-extension#ClientResponse)
**forbidden** | no Identity Cookie was send or user not authorized to change the client<br /> _(user not linked to that client)_ | -

#### Consumes 
- `application/json`

#### Produces
- `application/json`

## Delete client and linkage
```
DELETE /client/{intClientId}
```
#### Parameters
**Type** | **Name** | **Description** | **Schema**
--- | --- | --- | --- 
**Cookie** | **KEYCLOAK_IDENTITY**<br />_(required)_ | Keycloak Identity Cookie for authentication | string
**Path** | **clientId**<br />_(required)_ | client id of the client that should be deleted | string

#### Responses
**HTTP Code** | **Description** | **Schema**
--- | --- | ---
**default** | success | -
**forbidden** | no Identity Cookie was send or user not authorized to delete client<br /> _(user not linked to that client)_ | -

## Create linkage between client and user
```
POST /access
```
#### Parameters
**Type** | **Name** | **Description** | **Schema**
--- | --- | --- | --- 
**Cookie** | **KEYCLOAK_IDENTITY**<br />_(required)_ | Keycloak Identity Cookie for authentication | string
**Body** | **adminTokenInfo**<br />_(required)_ | administration token granting access to the client | { "adminToken": string } 

#### Responses
**HTTP Code** | **Description** | **Schema**
--- | --- | ---
**default** | success | -
**forbidden** | no Identity Cookie was send | -
**conflict** | invalid administration token | { "errorMessage": string }

#### Consumes 
- `application/json`

## Delete linkage between client and user
```
DELETE /access/{clientId}
```
#### Parameters
**Type** | **Name** | **Description** | **Schema**
--- | --- | --- | --- 
**Cookie** | **KEYCLOAK_IDENTITY**<br />_(required)_ | Keycloak Identity Cookie for authentication | string
**Path** | **clientId**<br />_(required)_ | client id of the client that link should be deleted | string 

#### Responses
**HTTP Code** | **Description** | **Schema**
--- | --- | ---
**default** | success | -
**forbidden** | no Identity Cookie was send or user not authorized to delete linkage<br /> _(user not linked to that client)_ | -


