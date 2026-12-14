---
name: elfsquad-api-requests
description: Reach any part of the Elfsquad CPQ product API that no other Elfsquad MCP tool covers, with SearchApiOperations, GetApiSchema, ApiRead and ApiWrite. Covers finding the operation, its parameters and body schema, sending the request, paging a long answer, and the refusals these tools give. Use for publishing a feature model, configurator steps, discounts, price lists, versions, settings, users and roles, or any entity or action without a dedicated tool, and before telling the user that something cannot be done.
---

# Calling the Elfsquad API directly

The other Elfsquad tools each do one job. Four tools reach everything else in the product API, with the
signed-in user's own roles and permissions:

| Tool | What it does |
|---|---|
| `SearchApiOperations` | Finds operations by words in their path, name or summary. Gives back method, path, parameters and body schema name. |
| `GetApiSchema` | Shows the fields of a body schema that a search result names. |
| `ApiRead` | Sends one GET request that changes nothing. |
| `ApiWrite` | Sends one request that changes data: POST, PUT, PATCH, DELETE, or GET for the few operations that change data behind a GET. |

Every call takes the `tenantHandle` from `SelectTenant` (see `elfsquad-getting-started`).

A dedicated tool is the better choice when one exists. It checks its input and answers in a shape the
other skills describe. Use these four when no tool fits. Use them before you tell the user that Elfsquad
cannot do something: if no tool is named after a task, that does not mean the API lacks it.

## Recipe: do something no other tool does

1. **Find the operation.** Call `SearchApiOperations` with `query` set to two or three words. Every word must
   appear in the operation's path, name, summary or tag. Path words are plural and lowercase, so
   `featuremodels publish` works better than `publish a model`. Each result is one line:

   ```
   PUT /api/2/featuremodels/{id}/publish — Feature models: Publish
     parameters: id (path), acceptConflicts (query), publishContent (query), …
   ```

   You get at most 30 results. If the list is cut, add a word. If it is empty, drop a word or try a synonym.
   One operation can show up under more than one API. Choose by prefix:

   | Prefix | API |
   |---|---|
   | `/api/2` | REST API: feature models, settings, steps, users and most actions |
   | `/data/1` | Data API (OData): any entity set, with `$filter`, `$select`, `$expand`, `$orderby`, `$top` |
   | `/configurator/3` | The configurator |
   | `/quotation/1` | Quotations |

2. **Read the body schema, if there is one.** A result with `body: Feature` takes a JSON body of that
   schema. Call `GetApiSchema` with `name` set to that name. Names are matched ignoring case. If the answer
   says several APIs have the name, repeat the call with `api` set to the prefix you will send to, such as
   `/data/1`. A `$ref` inside the schema names another schema, which you can expand the same way. Field
   names are camelCase. Enums take numbers unless the schema lists strings.

3. **Read the current state.** Before you change a record, `ApiRead` it. That gives you the ids you need
   and something to compare against afterwards.

4. **Say what will change.** Name the record, the change and the environment. Wait for the user's go-ahead
   before you overwrite or delete anything. `ApiWrite` takes effect immediately and has no undo.

5. **Send it.** Call `ApiWrite` with `method`, `path` and `body`:
   - `path` begins with the prefix and has every `{placeholder}` replaced by a real value. Query options go in
     the path too: `/api/2/featuremodels/<id>/publish?publishContent=true`.
   - `body` is the JSON object or array itself, not a string that holds JSON. For a large body, pass the
     same JSON as a file in `bodyFile`. Pass `body` or `bodyFile`, not both.

6. **Read it back** with `ApiRead`. If the change is missing, the request did not do what you meant.

## Reading

`ApiRead` takes `path` and an optional `offset`. It sends a GET and returns the API's answer as it is.

- The Data API is how you filter, sort and select on the server:
  `/data/1/Features?$top=10&$select=name,articleCode&$filter=salesPrice gt 5000&$orderby=name`.
  It needs the same permission as `QueryData` (tenant administrator, or `canUseOdata`). `QueryData` does
  the same job with named arguments, and `elfsquad-data-queries` describes it.
- Answers longer than 60,000 characters are cut, and the answer says where. To read on, call again with
  `offset` set to the number it names. Asking for less in the first place usually works better: a smaller
  `$top`, fewer fields in `$select`.
- Some GET operations change data. `ApiRead` refuses those with "… changes data, so it is sent with
  ApiWrite, method GET". Treat that as a write: tell the user, then send it with `ApiWrite` and `method: GET`.

## Errors

Failures use the shared error shape and codes from `elfsquad-getting-started`. These messages belong to the
API tools:

| Message | Meaning | What to do |
|---|---|---|
| "… is not available through these tools. The user does it in Elfsquad itself." | Credentials, passwords, two-factor, integration secrets, and replacing, exporting or discarding the whole database are withheld from these tools. | Tell the user to do it in the Elfsquad app. Don't look for another way. |
| "… does not take GET" (or another method) | The path exists but not with that method. | Search again and use a method the result lists. |
| `not_found` "Nothing answers …" | The path matches no route, or the id matches no record. | Check the path against the search result, and the id with a read. |
| `validation` naming fields, as "name: The Name field is required." | The body is missing a field or has a wrong value. | Fix the field with `GetApiSchema`, then send again. |
| `permission` | The user's role does not allow it. | Do not retry. Tell the user which permission the task needs. |
| A path that names a host, has `..` in it, or starts with another prefix | Refused before anything is sent. | Use a path that starts with one of the four prefixes. |

## Example: publish a feature model

Publishing makes the current draft the version that customers and sales users configure. Run it only when
the user asks.

1. `ValidateFeatureModelForPublish` with `modelId`. Continue only when `status` is `ready`, or when the user
   has accepted the findings (see `elfsquad-feature-models`).
2. Tell the user which model you will publish, and in which environment.
3. `ApiWrite` with `method: PUT` and `path: /api/2/featuremodels/<modelId>/publish`, without a body. With no
   query options it publishes the model's structure. `?publishContent=true` also publishes the Showroom
   content and the configurator steps. `SearchApiOperations` with `featuremodels publish` lists the other
   options.
4. The answer is the new version number.
5. On environments that archive quotations at publish time, open quotations of the old version can block
   the publish. The refusal then lists those quotations. Show the list to the user. Repeat with
   `?acceptConflicts=true` only if the user agrees, because that archives the listed quotations.
6. `ListFeatureModelVersions` with `featureModelId` shows the new version.
