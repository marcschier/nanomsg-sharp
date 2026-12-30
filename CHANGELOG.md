# Changelog

## 1.2.1

- Qualify MsQuic 2.6.5 as the Linux QUIC provider, replacing the 2.6.0 CI pin. The QUIC
  push/pull, pair, and request/reply tests pass with IP-literal endpoints under JIT on .NET 8,
  9, 10, and 11, and under NativeAOT on .NET 10 and 11.
- Library code and dependencies are unchanged from 1.2.0; the packaged README now documents the
  qualified MsQuic version. NanoMsgSharp does not bundle MsQuic.
  Applications load the system `libmsquic` on Linux or the runtime-bundled MsQuic on Windows.
- If you dial `quic://` by IP address with MsQuic 2.6.1 or later, use .NET 8.0.31, 9.0.21,
  10.0.13, 11.0.0, or a later runtime.

## 1.2.0

- Add .NET 11 assets to both packages without removing any existing target framework. Run the
  managed, native interop, and NativeAOT suites on .NET 11 alongside their existing targets.
- Update DtlsSharp to 1.2.0, the .NET 10 compatibility packages to 10.0.16, and Roslynator to 5.1.1.
  Update TUnit to 1.96.0 and use Rocks 11.0.1 for .NET 11 tests.
- Build with .NET SDK 11.0.101 and verify both published GitHub packages before NuGet.org promotion.
- Keep Linux CI on MsQuic 2.6.0 pending qualification of newer providers.

## 1.1.5

- Update DtlsSharp to 1.1.3 and raise the documented minimum for NanoMsgSharp.Dtls.
- Update .NET 10 compatibility packages to 10.0.15, PolySharp to 1.17.1, and TUnit to 1.85.0.
- Use the stable .NET SDK 10.0.404 and setup-dotnet action 6.1.0.

## 1.1.4

- Update the BCL compatibility packages to 10.0.14 and TUnit to 1.76.28.
- Use the stable .NET SDK 10.0.403.
- Update DtlsSharp to 1.1.2; retain all five supported target frameworks and the stable release channel.
- Keep the MsQuic 2.6.0 Linux CI compatibility pin pending qualification of newer providers.

## 1.1.3

- Update DtlsSharp to 1.1.1 and the BCL compatibility packages to 10.0.12.
- Update Nerdbank.GitVersioning to 3.10.94, Roslynator analyzers to 5.0.1,
  TUnit to 1.74.0, Rocks to 10.3.4, and code coverage tooling to 18.12.0.
- Use the stable .NET SDK 10.0.401 and update checkout, setup-dotnet, and NuGet login actions.
- Retain the last working stable MsQuic 2.6.0 in Linux CI until stable .NET servicing resolves
  the upstream IP-address handshake regression; do not change TLS validation or skip QUIC tests.
- Build benchmarks in CI and follow the upgraded test runner's coverage report location,
  retaining the 83% line-coverage gate.
- Serialize pipe shutdown with sends so reconnecting cannot complete a writer during frame writes
  or strand queued senders.
- Track accepted connection loops and await all reader owners during shutdown before completing
  their connections, preserving read buffers through `AdvanceTo` and propagating loop errors.
- Propagate WebSocket pump failures as transport I/O errors with the original exception preserved,
  so connection lifecycle handling recognizes remote disconnects.
- Restrict NuGet.org promotion to this repository's NanoMsgSharp and NanoMsgSharp.Dtls packages.
- Retain the stable release channel, assembly identities, and all five supported target frameworks.
