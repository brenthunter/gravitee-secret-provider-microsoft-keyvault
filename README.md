# gravitee-secret-provider-microsoft-keyvault

## Category

`secret-provider`

## Compatibility Matrix

| Gravitee Version | Secret Provider Microsoft-KeyVault | Product |
|------------------|------------------------------------|---------|
| 4.8.x            | 0.0.1                              | All     |


## Overview

Get secret from Microsoft Key Vault Secret Manager.

Authentication can be made via App ClientId+ClientSecret or ClientId+Certificate credentials authentication mechanism.

## Configuration

These are example configurations in `gravitee.yml`.

### Configuration-level Secrets

Will allow `secrets://microsoft-keyvault/...` in gravitee.yml

```YAML
secrets:
  microsoft-keyvault:
    enabled: true
    vaultUrl: ... 
    auth:
      provider: apikey # or certificate
      config:
        tenantId: ...
        clientId: ...
        clientSecret: ... #Not used when using sslCertificateFile
        # Other optional settings
        # sslVerify: true
        # sslCertificateFile: ....pfx
    watch:
      enabled: true
      pollIntervalSec: 60
```

### API-level Secrets

Will allow `{#secrets.get('/microsoft-keyvault/{YourSecretName}:secretValue')}` in API configuration
```YAML
api:
  secrets:
    providers:
      - plugin: microsoft-keyvault
        configuration:
          enabled: true
          vaultUrl: ... 
          auth:
            provider: apikey # or certificate
            config:
              tenantId: ...
              clientId: ...
              clientSecret: ... #Not used when using sslCertificateFile
              # Other optional settings
              # sslVerify: true
              # sslCertificateFile: ....pfx
          watch:
           enabled: true
           pollIntervalSec: 60
```


### Docker Compose Example
```YAML
services:
  ...
  gateway:
    ...
    environment:
      # SECRET MANAGERS (for API-level configuration) - Microsoft Key Vault Secrets
      - gravitee_api_secrets_providers_0_plugin=microsoft-keyvault
      - gravitee_api_secrets_providers_0_configuration_enabled=true
      - gravitee_api_secrets_providers_0_configuration_vaultUrl=...
      - gravitee_api_secrets_providers_0_configuration_auth_provider=apikey # or certificate
      - gravitee_api_secrets_providers_0_configuration_auth_config_tenantId=...
      - gravitee_api_secrets_providers_0_configuration_auth_config_clientId=...
      - gravitee_api_secrets_providers_0_configuration_auth_config_clientSecret=...
      # - gravitee_api_secrets_providers_0_configuration_auth_config_sslCertificateFile=/opt/graviteeio-gateway/microsoft-keyvault/YourCertificate.pfx #.pfx file (trusted)
      # - gravitee_api_secrets_providers_0_configuration_watch_enabled=true
      # - gravitee_api_secrets_providers_0_configuration_watch_pollIntervalSec=30
```
      
## Known Limitations

* JSON Secrets only (no plain text, or binary)
* No watch - will be added soon

