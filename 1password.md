Save a file as a document.

```console
op document create --title 'azure-service-principal.provisioning-owner.json / xxxx'\
 config/credentials/azure-service-principal.provisioning-owner.json
```

List and filter items using jq.

```console
op item list --format json | jq '.[] | select(.title | startswith("azure-service-principal.provisioning-owner.json")) | {"id":.id, "title":.title}'
{
  "id": "1****",
  "title": "azure-service-principal.provisioning-owner.json / xxxx"
}
{
  "id": "2****",
  "title": "azure-service-principal.provisioning-owner.json / yyyy "
}
{
  "id": "3****",
  "title": "azure-service-principal.provisioning-owner.json / zzzz"
}
```

Get documents by the condition.

```console
for id in $(op item list --format json | jq -r '.[] | select(.title | startswith("azure-service-principal.provisioning-owner.json")) | .id')
do
op document get $id | jq '{"appId":.appId}'
done
{
  "appId": "xxxxxxxx-0000-1111-0000-xxxxxxxxxxxx"
}
{
  "appId": "xxxxxxxx-0000-2222-0000-xxxxxxxxxxxx"
}
{
  "appId": "xxxxxxxx-0000-3333-0000-xxxxxxxxxxxx"
}
```

```console
op document get $(op item list --format json | jq -r '.[] | select(.title | startswith("azure-service-principal.provisioning-owner.json") and contains("xxxx")) | .id')
{
  "appId": "xxxxxxxx-0000-1111-0000-xxxxxxxxxxxx",
  "displayName": "provisioning-owner",
  "password": "********",
  "tenant": "xxxxxxxx-0000-1111-1111-xxxxxxxxxxxx"
}
```

## References

- https://developer.1password.com/docs/cli/reference/management-commands/document/
- https://developer.1password.com/docs/cli/reference/management-commands/item/
