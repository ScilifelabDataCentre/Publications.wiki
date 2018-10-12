There is an API for asking the server to fetch publications specified by PubMed identifier (PMID) or Digital Object Identifier (DOI; uses Crossref). An example script can be found in the `publications/scripts` directory.

**Note** that this API call fetches only one publication at a time.

Here is an example of client code using the third-party package `requests` for HTTP interaction. `base_url` is the base URL for the Publications server, and `apikey` is the API key defined for your account.

```
url = "{base_url}/api/publication".format(base_url=base_url.rstrip('/'))
headers = {'X-Publications-API-key': apikey}
data = dict(identifier=identifier, override=override, labels=labels)

response = requests.post(url, headers=headers, json=data)

if response.status_code != 200:
    raise ValueError("Error %s: %s" % (response.status_code, response.reason))
else:
    return response.json()['href']
```

The code can be found [here](https://github.com/pekrau/Publications/tree/master/publications/api).