To install packages in the `@spectrum` namespace, run the following command:

```
echo $'\n@spectrum:registry=https://artifactory.corp.adobe.com:443/artifactory/api/npm/npm-spectrum-release/\n
@a4u:registry=https://artifactory.corp.adobe.com:443/artifactory/api/npm/npm-a4u-release-local/\n' >> ~/.npmrc
```

To enable publish rights, run the following command:

```
curl -u$(whoami) "https://artifactory.corp.adobe.com/artifactory/api/npm/npm-spectrum-release/auth/spectrum" >> ~/.npmrc
```

You will need to re-run this command each time your LDAP password changes.