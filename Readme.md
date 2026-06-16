This is a sample project that provides an example for creating a custom connector that can run on Microsoft Graph Connector Agent (GCA). The project builds on the contracts provided by Microsoft to interact with GCA.

The project includes
    1. A Connector server that listens to queries from GCA
    2. Contracts defined by platform for interoperability
    3. Stubs for all the APIs defined in the contract

Project is built as a .net core based console application. Once configured correctly, GCA will be able to make calls into this application through GRPC protocol. The primary responsibility of the connector code is to help GCA during connection creation and later during crawling to fetch information from the datasource. Ensure the process is always running.

Execution flow:
    1. First step is connection creation flow. This happens on Microsoft Admin portal where Search admin goes through a series of steps to configure a connection. Many of these steps end up making calls into the connector code in the following order.
        a. ConnectionManagementServiceImpl.ValidateAuthentication
        b. ConnectionManagementServiceImpl.ValidateCustomConfiguration
        c. ConnectionManagementServiceImpl.GetDataSourceSchema
    2. Once the connection is created successfully, GCA will start calling crawler API to crawl the datasource and return the items. ConnectorCrawlerServiceImpl.GetCrawlStream would be called to read data from data source during full crawl and GetIncrementalCrawlStream will be called during incremental crawls.
    3. In case OAuth is selected as the authentication type, ConnectorOAuthServiceImpl.RefreshAccessToken would be called to refresh the Access token.

    Tutorial: https://learn.microsoft.com/en-us/graph/custom-connector-sdk-sample-create
    How to test code: https://learn.microsoft.com/en-us/graph/custom-connector-sdk-sample-test

---

## Newly Introduced Property Types: Principal and PrincipalCollection

This template now supports two new property types for representing users/identities in your datasource schema:

| Type | SourcePropertyType | Use when |
|---|---|---|
| `Principal` | `SourcePropertyType.Principal` | A single user/identity (e.g. item owner, author) |
| `PrincipalCollection` | `SourcePropertyType.PrincipalCollection` | A list of users/identities (e.g. approvers, reviewers) |

These types enable Microsoft Search to understand people-related properties and surface them correctly (e.g. filtering by author, showing approvers).

---

### Step 1 – Declare properties in the schema (GetDataSourceSchema)

In your `ConnectionManagementServiceImpl.GetDataSourceSchema`, add properties with the new types.
Use the `Label` field to map to a well-known Microsoft Search semantic label (e.g. `"CreatedBy"`, `"ReportedBy"`).

```csharp
// Single principal — e.g. the item owner
schema.PropertyList.Add(
    new SourcePropertyDefinition
    {
        Name = "Owner",
        Type = SourcePropertyType.Principal,
        DefaultSearchAnnotations = (uint)(SearchAnnotations.IsQueryable | SearchAnnotations.IsRetrievable),
        RequiredSearchAnnotations = (uint)(SearchAnnotations.IsQueryable | SearchAnnotations.IsRetrievable),
        DefaultSemanticLabels = { SearchPropertyLabel.CreatedBy },                  // maps to the well-known CreatedBy semantic label
        Description = "The user who owns this item",
    });

// Collection of principals — e.g. approvers
schema.PropertyList.Add(
    new SourcePropertyDefinition
    {
        Name = "Approvers",
        Type = SourcePropertyType.PrincipalCollection,
        DefaultSearchAnnotations = (uint)(SearchAnnotations.IsQueryable | SearchAnnotations.IsRetrievable),
        RequiredSearchAnnotations = (uint)(SearchAnnotations.IsQueryable | SearchAnnotations.IsRetrievable),
        DefaultSemanticLabels = { SearchPropertyLabel.ReportedBy },                 // maps to the well-known ReportedBy semantic label
        Description = "Users who approved this item",
    });
```

---

### Step 2 – Ingest principal values during crawl (GetCrawlStream)

When building the `SourcePropertyValueMap` for each crawl item, populate principal properties using `ScdPrincipal` (single) or `ScdPrincipalCollectionType` (collection). Identify the user by email address.

```csharp
// Single principal value
if (!string.IsNullOrEmpty(item.Owner))
{
    sourcePropertyValueMap.Values.Add(
        "Owner",
        new GenericType
        {
            PrincipalValue = new ScdPrincipal
            {
                Email = item.Owner,   // e.g. "alice@contoso.com"
            }
        });
}

// Collection of principal values
if (item.Approvers != null && item.Approvers.Count > 0)
{
    var approversCollection = new ScdPrincipalCollectionType();
    foreach (var approver in item.Approvers)
    {
        if (!string.IsNullOrEmpty(approver))
        {
            approversCollection.Values.Add(new ScdPrincipal
            {
                Email = approver,     // e.g. "bob@contoso.com"
            });
        }
    }

    sourcePropertyValueMap.Values.Add(
        "Approvers",
        new GenericType
        {
            PrincipalCollectionValue = approversCollection,
        });
}
```

---

### Notes

- `ScdPrincipal` identifies a user by `Email`. Ensure the email corresponds to a valid user in your Azure Active Directory tenant so Microsoft Search can resolve the identity.
- Principal properties support `IsQueryable` and `IsRetrievable` annotations. They do **not** support `IsSearchable` (full-text search is not applicable to identity values).
- If a principal value is null or empty, omit it from the `SourcePropertyValueMap` rather than adding an empty entry.
- The `DefaultSemanticLabels` field is optional but strongly recommended for principal properties — it enables Microsoft Search to surface the property correctly in the search results UX (e.g. people filters, "Created by" refiners).
- Max length supported for description property is 200 characters
