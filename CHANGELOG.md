# Changelog

## 0.1.2 (2026-12-24)

- Declare DSH 0.4 support in `engines.dsh`: the range is now
  `>=0.2.3-alpha.2 <0.5.0-0`.
- The header utilities slot and props the plugin uses, the `slots`/`locale`
  services, the session row `cwd` and the `webServer` route registration it
  relies on still exist in 0.4.0-alpha.1.
- This range is based on a static review of the DSH 0.4.0-alpha.1 source,
  not a runtime test on 0.4.0-alpha.1. After the first actual upgrade to 0.4,
  verify the session-header button, the default SSH host, and that
  `GET /plugins/remote-editor/api/info` returns 200 when signed in and 401
  when signed out.

## 0.1.1 (2026-12-19)

- Load on DSH 0.3: `engines.dsh` is now `>=0.2.3-alpha.2 <0.4.0-0`.
- The info route is login-fenced by the webServer's `auth: 'required'`
  admission instead of `ctx.connection.authorizeIndex()`. On DSH 0.2.3 that
  call fails, the route answered 400, and the default SSH host came back
  empty.
- The info route is registered inside an effect, so disabling or reloading
  the plugin removes it. Before, the route stayed mounted after the plugin
  stopped and the next activation failed with a duplicate-route error.

## 0.1.0 (2026-11-02)

First release.

- Session-header button that opens the workspace in Cursor, VS Code, VS Code
  Insiders or Windsurf on the browser's computer through
  `<scheme>://vscode-remote/ssh-remote+<host><path>` links.
- Settings panel for the editor and SSH host, stored in `localStorage`, with
  link preview and copy.
- Default host `<server account>@<page host>` from a login-fenced
  `GET /plugins/remote-editor/api/info`.
- English and Chinese UI.
