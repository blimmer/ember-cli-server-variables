# ember-cli-server-variables

> [!WARNING] > **This addon is deprecated and no longer maintained.** Plain `<meta>` tags and a small service replace it. See [Migrating](#migrating).

This addon generated `<meta>` tags in `index.html` for your server to fill in, and provided a service to read them.
You can do both without an addon, in classic and Vite-based Ember apps.

Published versions stay on npm. For the original documentation, see the [v4.0.0 README](https://github.com/blimmer/ember-cli-server-variables/blob/v4.0.0/README.md).

## Migrating

This example replaces the following configuration:

```js
// config/environment.js
ENV.serverVariables = {
  tagPrefix: "my-app",
  vars: ["app-token", "user-location", "json-data"],
};

if (environment === "development") {
  ENV.serverVariables.defaults = {
    "app-token": "dev-app-token",
    "user-location": "Denver",
  };
}
```

### 1. Add the tags to `index.html`

The file is `app/index.html` in classic apps and `index.html` in Vite apps.
Replace `{{content-for "server-variables"}}` with one tag for each entry in `vars`:

```html
<meta name="my-app-app-token" content="" />
<meta name="my-app-user-location" content="" />
<meta name="my-app-json-data" content="" />
```

Each name is the prefix, a dash, and the variable name. If you did not set `tagPrefix`, the prefix is your `modulePrefix`.
Keep the names the same so that your server can still find the tags.

### 2. Move the defaults

Replace the `serverVariables` block in `config/environment.js` with only the default values:

```js
if (environment === "development") {
  ENV.serverVariables = {
    appToken: "dev-app-token",
    userLocation: "Denver",
  };
}
```

The addon wrote defaults into the HTML. The service below reads them from the config instead, so the tags stay empty until your server fills them in.

### 3. Add the service

Replace `my-app` with your app's name in the import, and with your prefix in `readMeta`:

```js
// app/services/server-variables.js
import Service from "@ember/service";
import config from "my-app/config/environment";

const defaults = config.serverVariables ?? {};

function readMeta(name) {
  if (typeof document === "undefined") {
    return undefined;
  }

  const tag = document.querySelector(`meta[name="my-app-${name}"]`);
  return tag?.content || undefined;
}

export default class ServerVariablesService extends Service {
  get appToken() {
    return readMeta("app-token") ?? defaults.appToken;
  }

  get userLocation() {
    return readMeta("user-location") ?? defaults.userLocation;
  }

  get jsonData() {
    const json = readMeta("json-data");
    return json ? JSON.parse(json) : defaults.jsonData;
  }
}
```

The addon ran `JSON.parse` on every value, so `"42"` became a number and `"true"` became a boolean.
Convert those values in their getters if your app depends on that.

### 4. Update the code that reads the variables

The service name is unchanged, so existing injections still work. Read properties directly instead of calling `.get()`:

```diff
- this.serverVariables.get('user-location')
+ this.serverVariables.userLocation
```

### 5. Remove the addon

```
npm uninstall ember-cli-server-variables
```

### FastBoot

FastBoot does not provide a global `document`, so the service returns your defaults during server-side rendering.
To use per-request values there, read them from the [`fastboot` service](https://github.com/ember-fastboot/ember-cli-fastboot#fastboot-service).

## License

This project is licensed under the [MIT License](LICENSE.md).
