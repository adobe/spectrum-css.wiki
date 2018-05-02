To install packages in the `@spectrum` namespace, run the following command:

```
echo $'\n@spectrum:registry=https://artifactory.corp.adobe.com:443/artifactory/api/npm/npm-spectrum-release/\n' >> ~/.npmrc
```

To enable publish rights, run the following command:

```
curl -u$(whoami) "https://artifactory.corp.adobe.com/artifactory/api/npm/npm-spectrum-release/auth/spectrum" >> ~/.npmrc
```

You will need to re-run this command each time your LDAP password changes.