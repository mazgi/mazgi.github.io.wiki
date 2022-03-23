## Locations

```console
az account list-locations | jq -r '.[].name'
```

Show latest k8s versions on each location.

```console
for location in $(az account list-locations | jq -r '.[].name')
do
  echo -n "$location: "
  (az aks get-versions --location $location 2> /dev/null || echo '{"orchestrators":[{"orchestratorVersion":"(NoRegisteredProviderFound)"}]}') | jq '.orchestrators[-1].orchestratorVersion'
done
```
