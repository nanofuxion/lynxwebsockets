# lynxwebsockets

Lightweight WebSocket native module and JS polyfill for LynxJS.

This package provides a native WebSocket bridge (Android + iOS) and a small JS polyfill that exposes a global `WebSocket` implementation which forwards calls to the native layer and receives events via the Lynx global event emitter.

Summary
- JS polyfill: `index.js` — installs a `global.WebSocket` class that delegates to `NativeModules.LynxWebSocketModule`.
- Types: `src/typing.d.ts` — TypeScript declarations for the native module and global WebSocket.
- Android: `android/src/main/kotlin/.../LynxWebSocketModule.kt` — OkHttp-based implementation.
- iOS: `ios/lynxwebsockets/lynxwebsockets/Classes/LynxWebSocketModule.swift` — URLSessionWebSocketTask-based implementation (with event emission).
- Tamer config: `tamer.json` — tells `tamer4lynx` how to link the native module.

API (JS)
- global.WebSocket(url)
  - Methods: `send(message)`, `close(code?, reason?)`
  - Event callbacks: `onopen`, `onmessage`, `onerror`, `onclose`

Native module methods (exposed on `NativeModules.LynxWebSocketModule`):
- `connect(url: string, id: number)`
- `send(id: number, message: string)`
- `close(id: number, code: number, reason: string)`

Event contract
- The native modules emit global events using the Lynx runtime. The JS polyfill listens for these events and dispatches them to the appropriate WebSocket instance. Event names used by the native module:
  - `websocket:open` (payload: { id })
  - `websocket:message` (payload: { id, data })
  - `websocket:error` (payload: { id, message })
  - `websocket:close` (payload: { id, code, reason })

File layout
- `index.js` — JS polyfill that wires `WebSocket` to the native module.
- `src/typing.d.ts` — TypeScript declarations for consumers.
- `android/` — Android native implementation and Gradle files.
- `ios/lynxwebsockets/` — iOS podspec and native sources.
- `tamer.json` — module metadata used by `tamer4lynx`.

Using with tamer4lynx
1. Ensure this package lives in your workspace under `packages/lynxwebsockets`.
2. `tamer.json` is already present and points to the Android module and iOS podspec. Example:

```json
{
  "android": {
    "moduleClassName": "com.nanofuxion.lynxwebsockets.LynxWebSocketModule",
    "sourceDir": "android"
  },
  "ios": {
    "podspecPath": "ios/lynxwebsockets",
    "moduleClassName": "LynxWebSocketModule"
  }
}
```

3. Link the module into your host app from the repo root:

```
t4l link --both
```

4. After linking, use the global `WebSocket` in your Lynx JS code as a drop-in replacement for browser WebSocket.

Example usage (JS)

```js
const ws = new WebSocket('wss://echo.websocket.org');
ws.onopen = () => ws.send('hello');
ws.onmessage = (e) => console.log('message', e.data);
ws.onerror = (err) => console.error(err);
ws.onclose = (evt) => console.log('closed', evt.code, evt.reason);
```

Development / verification
- iOS: validate the podspec with CocoaPods: `pod lib lint packages/lynxwebsockets/ios/lynxwebsockets.podspec`
- Android: build the module with Gradle from `packages/lynxwebsockets/android`.

Notes
- The iOS `emitEvent` currently uses `NotificationCenter` as a placeholder — adjust to your Lynx runtime's event emission if needed.
- If you need binary message support or custom event shapes, update both native implementations and the JS polyfill accordingly.

If you'd like, I can add a lightweight JS wrapper that exposes a Promise-based connect API and add an example in `packages/example` demonstrating use.
