# BlazoradeRequestFactory Class

This service class is used to create [`HttpRequestMessage`](https://docs.microsoft.com/dotnet/api/system.net.http.httprequestmessage) objects that have the Authorization header set to bearer with an access token acquired from the [`BlazoradeMsalService`](./BlazoradeMsalService) class.