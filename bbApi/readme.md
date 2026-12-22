
dotnet user-secrets init

dotnet user-secrets set "AzureAd:ClientId" "12345"
dotnet user-secrets set "AzureAd:ClientSecret" "12345"

All /api/msgraph endpoints need a bearer token for this API. The groups endpoints also
need the `Groups.Admin` app role: define it on the API's Entra app registration, then
assign it to users/groups (or client apps) under the matching Enterprise application.

/groups/<adminunitname>
X add group to admin unit
X move group to admin unit
X is group member
X is role member
X is admin unit member
- get all members of above (paged)

/apps
X create basic app
- add/remove role on app
- get app roles
- add/remove group or user to app role
