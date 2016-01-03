When Azure AD authentication is enabled in the Azure portal, user information can be extracted using the following header:

```csharp
IEnumerable<string> res;
Request.Headers.TryGetValues("X-MS-CLIENT-PRINCIPAL-NAME",out res);
```

