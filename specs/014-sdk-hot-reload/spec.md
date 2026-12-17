# SDK Hot Reload in browser apps

For .NET 10 and later, Bootstrap leaves Hot Reload to the WebAssembly SDK when the SDK enables its managed agent and provides the browser initializer. In this case Bootstrap does not package `Uno.Wasm.MetadataUpdater` in the app or register Uno's `Blazor._internal` callbacks. The SDK's `dotnet watch` integration activates the agent; normal startup does not require a watch server.

Non-optimized Mono browser builds that target .NET 9 or use an SDK without an enabled agent and initializer retain Uno's existing bridge. The fallback assembly targets .NET 9. `WasmEnableHotReload=false` disables the fallback as well as the SDK agent. The fallback also respects `EnableHotReloadInRuntimeConfigDevFile=false`, and is not installed for optimized builds, WebWorker mode, or CoreCLR.

Design-time builds do not regenerate Uno's static web assets. This keeps the files currently served by `dotnet watch` intact until its next real build.

Debugger behavior, native linking, and CoreCLR adoption are out of scope. See [Bootstrap #1075](https://github.com/unoplatform/Uno.Wasm.Bootstrap/issues/1075) and [runtime #139420](https://github.com/dotnet/runtime/issues/139420).

## Validation

- With an SDK that supplies the agent, launch a .NET 10 and a .NET 11 Mono browser app under `dotnet watch`. Verify that a managed method edit is observable in the running document before any refresh and that the SDK agent is loaded instead of the Uno agent.
- Check that .NET 9 and SDKs without the initializer select the Uno agent, that opting out or building a WebWorker does not select it, and that a design-time build leaves the last generated `uno-config.js` unchanged.
