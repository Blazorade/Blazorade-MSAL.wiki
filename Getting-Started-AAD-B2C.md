# Getting Started With Azure AD B2C

Blazorade MSAL supports also Azure AD B2C. The only thing that you need to do differently with AAD B2C is the configuration and setup. All other aspects of your application remain the same regardsless of whether you use Azure AD or Azure AD B2C. Of course your tokens will contain different information and a different set of claims and scopes, but otherwise there is no difference.

## Configuration

With Azure AD, you configure `clientId` and `tenantId` options, as described in [Getting Started](Getting-Started). With Azure AD B2C, you need to change `tenantId` to `authority`. In fact, you could use `authority` with Azure AD as well, but using the `tenantId` is just more convenient for you. For detailed information about authority and how you use it, see [Authority](Authority).

To configure your application for Azure AD B2C, you can use the following application settings.

``` JSON
{
    "myApp": {
        "clientId": "<You application's client ID>",
        "authority": "https://<tenant>.b2clogin.com/<tenant>.onmicrosoft.com/<policy>"
    }
}
```

If you authenticate your users with Azure AD B2C, then you also need to register your application in the same AAD B2C tenant.

## Startup Configuration

When you have your application settings, you need to initialize Blazorade MSAL with that information. You do that in the startup routines of your application. In Blazor Server applications, you put them in the `Startup` class. In Blazor WebAssembly applications this is typically done in the `Program` class. The sample below shows how you add it in a Blazor WebAssembly class.

``` C#
public static async Task Main(string[] args)
{
    var builder = WebAssemblyHostBuilder.CreateDefault(args);
    builder.RootComponents.Add<App>("#app");

    builder.Services.AddScoped(sp => new HttpClient { BaseAddress = new Uri(builder.HostEnvironment.BaseAddress) });

    //--------------------------------------------------------------------
    // This is the section you add to your Program class. The rest of
    // the code comes as standard with the template.
    builder.Services.AddBlazoradeMsal((provider, options) =>
    {
        var config = provider.GetRequiredService<IConfiguration>();

        var myAppConfig = config.GetSection("myApp");
        options.ClientId = myAppConfig.GetValue<string>("clientId");
        options.Authority = myAppConfig.GetValue<string>("authority");
    });
    //--------------------------------------------------------------------

    await builder.Build().RunAsync();
}
```

The same AddBlazoradeMsal method can be used also in a Blazor Server application, as shown in [Getting Started](Getting-Started).
