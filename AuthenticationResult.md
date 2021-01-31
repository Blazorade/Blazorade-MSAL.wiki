# AuthenticationResult Class

Container class for access tokens and identity tokens and related information. Returned by most of the methods on the [`BlazoradeMsalService`](BlazoradeMsalService) service class.

## Properties

|Name|Type|Description|
|----|----|-----------|
|Authority|string|The URI of the authority that issued the token.|
|UniqueId|string|The unique ID for the account.|
|TenantId|string|The ID of the tenant that issued the token.|
|TokenType|string|The type of token. Typically `Bearer`.|
|IdToken|string|The ID token.|
|IdTokenClaims|Dictionary&lt;string, object&gt;|The claims included in the `IdToken`.|
|AccessToken|string|The access token.|
|Scopes|List&lt;string&gt;|A list of scopes that are included in the access token.|
|ExpiresOn|DateTimeOffset|An expiration timestamp for the token.|
|Account|[Account](Account)|The account represented by the ID token.|
|FromCache|bool|Specifies whether the token was acquired from cache.|

## Usage

