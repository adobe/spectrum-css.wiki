To install packages in the `@spectrum` namespace, add the following to your `~/.npmrc`:

```
@spectrum:registry=https://artifactory.corp.adobe.com:443/artifactory/api/npm/npm-spectrum-release/
```

To enable publish rights, run the following command:

```
curl -u$(whoami) "https://artifactory.corp.adobe.com/artifactory/api/npm/npm-spectrum-release/auth/spectrum" >> ~/.npmrc
```

You will need to re-run this command each time your LDAP password changes.