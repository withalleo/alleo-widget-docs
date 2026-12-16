[**@withalleo/alleo-widget**](../README.md)

---

[@withalleo/alleo-widget](../globals.md) / BackendProxyHelper

# Class: BackendProxyHelper

Manages secure backend API connections with automatic authentication and token management.

Provides a comprehensive interface for making authenticated requests to backend services,
handling API key management at deployment/organization/custom scopes, token caching,
and settings UI generation. Supports multiple authentication scopes and automatic
token refresh. Essential for widgets that need to communicate with external APIs securely.

## Examples

```typescript
// Initialize with connection ID from manifest
const backend = new BackendProxyHelper('myApiConnection')

// Make authenticated GET request
const response = await backend.request('/api/users')
const data = await response.json()

// Make POST request with JSON body and parse the response
const result = await backend.requestJson('/api/data', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ name: 'John' }),
})

// Check connection status
if (await backend.getStatus()) {
    console.log('Connection is operational')
}
```

```typescript
// Ask ChatGPT a question through the proxy - the API key never reaches the widget
type ChatCompletion = { choices: { message: { content: string } }[] }

const chatGpt = new BackendProxyHelper(WidgetSettings.settings.OpenAiApiKeyId || 'OpenAiApiKey')

async function askChatGpt(question: string): Promise<string> {
    if (!(await chatGpt.getStatus())) throw new Error('No OpenAI key configured for this widget')

    const completion = await chatGpt.requestJson<ChatCompletion>(
        'https://api.openai.com/v1/chat/completions',
        {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({
                model: 'gpt-4o-mini',
                messages: [
                    { role: 'system', content: 'You are a helpful assistant inside an Alleo widget.' },
                    { role: 'user', content: question },
                ],
            }),
        },
        2,
    )

    return completion.choices[0]?.message?.content ?? ''
}

// Usage: console.log(await askChatGpt('Summarize this board in one sentence'))
```

Matching `manifest.json` entry for the ChatGPT connection above. The `config` block becomes
`WidgetSettings.settings`, and every connection needs its own `backend-proxy-<connectionId>` settings scope.
`BackendSchemas` is only used for the custom-key flow (`AllowCustomApiConnection`): it tells the platform how the
secret is attached (`template` uses the `<Name>={{secret.token}}` format) and hard-limits which URLs may receive it.

```json
{
    "config": {
        "OpenAiApiKeyId": "OpenAiApiKey",
        "ExternalBackendConnections": {
            "OpenAiApiKey": {
                "DisplayName": "OpenAI ChatGPT API",
                "PrivacyPolicyUrl": "https://openai.com/policies/privacy-policy",
                "EnableUI": true,
                "DefaultScope": "deployment",
                "EnableChangingScope": true,
                "UseOrganizationKeyOverDeploymentKey": true,
                "DeploymentSharedSecretId": "OpenAiApiKey",
                "OrganizationSharedSecretId": "OpenAiApiKey",
                "AllowDeploymentSharedSecret": true,
                "AllowOrganizationSharedSecret": true,
                "AllowCustomDeploymentSharedSecret": false,
                "AllowCustomOrganizationSharedSecret": false,
                "AllowCustomApiConnection": true,
                "BackendSchemas": [
                    {
                        "method": "Header",
                        "connection": "Http",
                        "template": "Authorization=Bearer {{secret.token}}",
                        "allowedUrls": ["https://api.openai.com/v1/chat/completions"]
                    }
                ]
            }
        }
    },
    "settingsScopes": ["backend-proxy-OpenAiApiKey", "default-network", "settings-dialog"]
}
```

```typescript
// Expose the connection settings (status, scope selector, custom key button) to the user.
// `options` is already a Formly field list, so it can be spread anywhere into objectSettings.
haptic.objectSettings = [...ownSettings, ...chatGpt.options]

// Or nest it under an "Advanced settings" group inside a settings dialog
new SettingsDialogHelper({
    fields: [
        {
            type: 'tabs',
            vertical: true,
            fieldGroup: [
                {
                    props: { label: 'your settings' },
                    fieldGroup: [...ownSettings],
                },
                {
                    props: { label: 'Advanced settings' },
                    fieldGroup: [...chatGpt.options],
                },
            ],
        },
    ],
}).openSettingsDialog()
```

For these examples to work, you might have to add these keys in the Alleo organization admin. You have to name the key as the key ID you used. Eg. `OpenAiApiKey`

## Constructors

### Constructor

```ts
new BackendProxyHelper(connectionId?: string, helperSettings?: BackendProxyHelperSettings): BackendProxyHelper;
```

Creates a BackendProxyHelper instance for managing authenticated backend connections.

Sets up token caching, scope management, and watches for API key changes.
The connection ID should match a backend configuration defined in the widget's
deployment settings.

#### Parameters

| Parameter         | Type                                                                          | Default value | Description                                                                            |
| ----------------- | ----------------------------------------------------------------------------- | ------------- | -------------------------------------------------------------------------------------- |
| `connectionId?`   | `string`                                                                      | `'default'`   | The connection identifier from deployment settings matching the backend configuration. |
| `helperSettings?` | [`BackendProxyHelperSettings`](../type-aliases/BackendProxyHelperSettings.md) | `{}`          | Additional configuration options.                                                      |

#### Returns

`BackendProxyHelper`

## Properties

### cachedToken

```ts
protected cachedToken: string = undefined;
```

Cached authorization token. Cleared on scope or API key change and on expiry.

---

### connectionId

```ts
readonly connectionId: string = 'default';
```

The connection identifier from deployment settings matching the backend configuration.

---

### helperSettings

```ts
protected readonly helperSettings: BackendProxyHelperSettings = {};
```

Additional configuration options.

---

### optionListHideAdditionalCheck

```ts
optionListHideAdditionalCheck: (m: FormlyFieldConfig) => boolean
```

Additional hide predicate evaluated for every settings UI field.
When it returns `true` the field is hidden. Reassign to conditionally suppress backend UI options.

#### Parameters

| Parameter | Type                |
| --------- | ------------------- |
| `m`       | `FormlyFieldConfig` |

#### Returns

`boolean`

---

### defaultTimeoutInMs

```ts
readonly static defaultTimeoutInMs: number;
```

Fallback timeout in milliseconds used for all proxy requests when no per-request timeout is specified.

## Accessors

### customKey

#### Get Signature

```ts
get customKey(): string;
```

##### Returns

`string`

#### Set Signature

```ts
set customKey(value: string): void;
```

##### Parameters

| Parameter | Type     |
| --------- | -------- |
| `value`   | `string` |

##### Returns

`void`

---

### customKeyHandler

#### Get Signature

```ts
get customKeyHandler(): string;
```

Widget data field key used to persist and retrieve the custom API key for this connection.

##### Returns

`string`

---

### options

#### Get Signature

```ts
get options(): FormlyFieldConfig<FormlyFieldProps & {
[additionalProperties: string]: any;
}>[];
```

Formly field configurations for the backend connection settings panel.
Returns an empty array when `EnableUI` is `false` in deployment settings.

##### Returns

`FormlyFieldConfig`\<`FormlyFieldProps` & \{
\[`additionalProperties`: `string`\]: `any`;
\}\>[]

---

### scope

#### Get Signature

```ts
get scope(): BackendKeyConfigurationScope;
```

Returns the currently used secret scope.

##### Warning

TODO This does not recognizes organization keys, and reports them as 'deployment'

##### Returns

[`BackendKeyConfigurationScope`](../enumerations/BackendKeyConfigurationScope.md)

#### Set Signature

```ts
set scope(value: BackendKeyConfigurationScope): void;
```

##### Parameters

| Parameter | Type                                                                              |
| --------- | --------------------------------------------------------------------------------- |
| `value`   | [`BackendKeyConfigurationScope`](../enumerations/BackendKeyConfigurationScope.md) |

##### Returns

`void`

---

### scopeHandler

#### Get Signature

```ts
get scopeHandler(): string;
```

Widget data field key used to persist and retrieve the selected [BackendScope](../enumerations/BackendKeyConfigurationScope.md) for this connection.

##### Returns

`string`

---

### settings

#### Get Signature

```ts
get settings(): Required<BackendConfiguration>;
```

##### Returns

`Required`\<`BackendConfiguration`\>

#### Set Signature

```ts
set settings(value: Required<BackendConfiguration>): void;
```

##### Parameters

| Parameter | Type                                 |
| --------- | ------------------------------------ |
| `value`   | `Required`\<`BackendConfiguration`\> |

##### Returns

`void`

## Methods

### connectWebSocket()

```ts
connectWebSocket(url: string, protocols?: string | string[]): Promise<WebSocket>;
```

Opens an authenticated WebSocket connection through the Alleo secrets proxy.

The proxy adds the secret to the handshake as described by the secret's backend schema
(`connection: 'WebSocket'`), so the secret never reaches the widget. The token is only used to
establish the connection; reconnecting after a close requests a fresh one when needed.

#### Parameters

| Parameter    | Type                   | Description                                                                                            |
| ------------ | ---------------------- | ------------------------------------------------------------------------------------------------------ |
| `url`        | `string`               | The `wss://` target URL. It must be listed in the `allowedUrls` of a `WebSocket` schema of the secret. |
| `protocols?` | `string` \| `string`[] | Optional WebSocket sub-protocols.                                                                      |

#### Returns

`Promise`\<`WebSocket`\>

The proxied socket, still in the `CONNECTING` state.

#### Throws

If the authorization token cannot be obtained.

---

### getStatus()

```ts
getStatus(): Promise<boolean>;
```

Returns `true` if a valid authorization token can be obtained for the current connection scope.

#### Returns

`Promise`\<`boolean`\>

---

### getStatusDisplay()

```ts
getStatusDisplay(serviceDisplayName?: string): FormlyFieldConfig<FormlyFieldProps & {
[additionalProperties: string]: any;
}>[];
```

Returns Formly field configurations for a status indicator showing whether the current connection is operational.
The indicator updates on init by attempting to retrieve a token.

#### Parameters

| Parameter             | Type     | Default value | Description                                           |
| --------------------- | -------- | ------------- | ----------------------------------------------------- |
| `serviceDisplayName?` | `string` | `''`          | Optional label shown alongside the connection status. |

#### Returns

`FormlyFieldConfig`\<`FormlyFieldProps` & \{
\[`additionalProperties`: `string`\]: `any`;
\}\>[]

Formly fields containing the status template.

---

### getToken()

```ts
protected getToken(): Promise<string>;
```

Retrieves the authorization token, either from cache or by requesting a new one.
Tokens are cached until they expire (with a 30-second safety margin).

#### Returns

`Promise`\<`string`\>

The authorization token.

#### Throws

If no key or provider is found for the configured shared secret, or if the token exchange fails.

---

### openKeyManager()

```ts
openKeyManager(): Promise<void>;
```

Opens the key manager dialog for editing and updating the custom key.
If the dialog is closed without providing a key, the method returns undefined.
If a valid key is provided, it updates the custom key, scope, and cached token information.

#### Returns

`Promise`\<`void`\>

A promise that resolves when the key manager operation is complete.

---

### request()

```ts
request(
   url: string,
   params?: Omit<RequestInit, "credentials" | "mode">,
   retryNumber?: number | boolean,
   timeoutMs?: number
): Promise<Response>;
```

Makes an authenticated request to the specified URL through the backend proxy.
Automatically obtains and attaches an authorization token. Retries once on timeout
with an increased timeout (1.75×).

#### Parameters

| Parameter      | Type                                                 | Default value | Description                                                                                               |
| -------------- | ---------------------------------------------------- | ------------- | --------------------------------------------------------------------------------------------------------- |
| `url`          | `string`                                             | `undefined`   | The URL to request.                                                                                       |
| `params?`      | `Omit`\<`RequestInit`, `"credentials"` \| `"mode"`\> | `...`         | Standard fetch options (defaults to a JSON GET request).                                                  |
| `retryNumber?` | `number` \| `boolean`                                | `0`           | Number of retries on timeout. Pass `0` or `true` to disable retries. A boolean `false` is treated as `1`. |
| `timeoutMs?`   | `number`                                             | `...`         | Timeout in milliseconds. Defaults to the connection's configured timeout.                                 |

#### Returns

`Promise`\<`Response`\>

The proxied response.

#### Throws

If the authorization token cannot be obtained or the request fails after all retries.

---

### requestJson()

```ts
requestJson<T>(
   url: string,
   params?: Omit<RequestInit, "credentials" | "mode">,
   retryNumber?: number | boolean,
   timeoutMs?: number,
   returnContentOnError?: boolean
): Promise<T>;
```

Makes an authenticated request and returns the parsed JSON response.

#### Type Parameters

| Type Parameter                    |
| --------------------------------- |
| <a id="type-parameter-t"></a> `T` |

#### Parameters

| Parameter               | Type                                                 | Default value | Description                                                                                                |
| ----------------------- | ---------------------------------------------------- | ------------- | ---------------------------------------------------------------------------------------------------------- |
| `url`                   | `string`                                             | `undefined`   | The URL to request.                                                                                        |
| `params?`               | `Omit`\<`RequestInit`, `"credentials"` \| `"mode"`\> | `...`         | Standard fetch options (defaults to a JSON GET request).                                                   |
| `retryNumber?`          | `number` \| `boolean`                                | `0`           | Number of retries on timeout. Pass `0` or `true` to disable retries.                                       |
| `timeoutMs?`            | `number`                                             | `...`         | Timeout in milliseconds. Defaults to the connection's configured timeout.                                  |
| `returnContentOnError?` | `boolean`                                            | `false`       | When `true`, attempts to parse and return the JSON body even on non-success responses instead of throwing. |

#### Returns

`Promise`\<`T`\>

The parsed JSON response body.

#### Throws

If the response is not successful (and `returnContentOnError` is `false`), or if the body cannot be parsed as JSON.

---

### getAuthorizationToken()

```ts
static getAuthorizationToken(id: string): Promise<OAuthTokenDto>;
```

Exchanges a secret provider ID for a time-limited authorization token.

#### Parameters

| Parameter | Type     | Description             |
| --------- | -------- | ----------------------- |
| `id`      | `string` | The secret provider ID. |

#### Returns

`Promise`\<`OAuthTokenDto`\>

---

### getAuthorizationTokenForObject()

```ts
static getAuthorizationTokenForObject(id: string): Promise<OAuthTokenDto>;
```

Exchanges a widget-object-scoped secret ID for a time-limited authorization token.

#### Parameters

| Parameter | Type     | Description                  |
| --------- | -------- | ---------------------------- |
| `id`      | `string` | The object-scoped secret ID. |

#### Returns

`Promise`\<`OAuthTokenDto`\>

---

### listSecretsAvailableForBoard()

```ts
static listSecretsAvailableForBoard(id: string): Promise<ThirdPartyConnectionApiDto[]>;
```

Retrieves all secrets available to the current board for the given provider ID.

#### Parameters

| Parameter | Type     | Description                        |
| --------- | -------- | ---------------------------------- |
| `id`      | `string` | The secret provider ID to look up. |

#### Returns

`Promise`\<`ThirdPartyConnectionApiDto`[]\>

---

### proxyRequest()

```ts
static proxyRequest(
   url: string,
   token: string,
   params: Omit<RequestInit, "credentials" | "mode">
): Promise<Response>;
```

Forwards an authenticated HTTP request through the Alleo backend proxy.

#### Parameters

| Parameter | Type                                                 | Description                                                                            |
| --------- | ---------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `url`     | `string`                                             | The target URL.                                                                        |
| `token`   | `string`                                             | The authorization token obtained from [getAuthorizationToken](#getauthorizationtoken). |
| `params`  | `Omit`\<`RequestInit`, `"credentials"` \| `"mode"`\> | Standard fetch options excluding credentials and mode.                                 |

#### Returns

`Promise`\<`Response`\>

---

### proxyWebSocket()

```ts
static proxyWebSocket(
   url: string,
   token: string,
   protocols?: string | string[]
): WebSocket;
```

Opens a WebSocket connection through the Alleo secrets proxy.

#### Parameters

| Parameter    | Type                   | Description                                                                            |
| ------------ | ---------------------- | -------------------------------------------------------------------------------------- |
| `url`        | `string`               | The `wss://` target URL.                                                               |
| `token`      | `string`               | The authorization token obtained from [getAuthorizationToken](#getauthorizationtoken). |
| `protocols?` | `string` \| `string`[] | Optional WebSocket sub-protocols.                                                      |

#### Returns

`WebSocket`

The proxied socket, still in the `CONNECTING` state.
