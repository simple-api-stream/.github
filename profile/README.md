# simple-api-stream

Streaming utilities for **incremental JSON, XML, CSV, TOML, INI, YAML, SSE, CBOR, MessagePack, Multipart, BSON, Protobuf wire-format, URL-encoded (`application/x-www-form-urlencoded`), and TAR archive processing** built on the [Web Streams API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Streams_API).

Text and binary streams are parsed chunk by chunk into a flat sequence of **events** — **SAJ** (Simple API for JSON), **SAX** (Simple API for XML), **SAC** (Simple API for CSV), **SAT** (Simple API for TOML), **SAI** (Simple API for INI), **SAY** (Simple API for YAML), **SSE** events (`text/event-stream`), **SACB** (Simple API for CBOR), **SAMP** (Simple API for MessagePack), **Multipart** events (RFC 2046 / RFC 7578), **SAB** (Simple API for BSON), **SAPB** (Simple API for Protobuf wire format), **SAU** (Simple API for URL-encoded), and **TAR** archive events (POSIX USTAR / PAX / GNU). You can consume the events directly, rebuild JavaScript objects / ASTs / DOM nodes / `URLSearchParams` / Fetch `Response`s / streaming `TarEntry` objects from them, convert between formats, or serialize them back into text or binary. Because every component is a standard `ReadableStream`, `WritableStream`, or `TransformStream`, they compose naturally with `pipeThrough()` / `pipeTo()` and respect backpressure.

## ✨ Highlights

- **Zero external runtime dependencies**
- **Web Streams native** — works anywhere Web Streams are supported (Node.js, browsers, Deno, Bun, edge runtimes, …)
- **TypeScript-first ESM packages** — ships with full type definitions (also directly `require()`-able via Node.js `require(esm)`)
- **Modular monorepo** — install only the format packages you need
- **Unified format-agnostic API** — every format package exports the same flat top-level names (`TextToEventTransformStream` / `BinaryToEventTransformStream`, `TextToEventWritableStream` / `BinaryToEventWritableStream`, `ResolveToEventReadableStream`, `parseResponse`, etc.); use ESM namespace imports when combining formats
- **Cross-format bridges** — optional `./json` entry points bridge XML, CSV, TOML, INI, YAML, SSE, CBOR, MessagePack, BSON (Extended JSON v2), and URL-encoded event streams directly to and from SAJ (JSON) event streams, plus `./toml` bridging INI ⇔ TOML
- **Fetch `Response` / `Request` helpers** — `parseResponse` in every format package accepts `Response`, `Request`, or any `{ headers, body }` (`ResponseLike`) with automatic `Content-Type` validation and `charset` detection

## 📦 Packages

| Package | npm | Description |
|---------|-----|-------------|
| [`@simple-api-stream/core`](https://github.com/simple-api-stream/simple-api-stream/tree/main/packages/core) | [![npm](https://img.shields.io/npm/v/@simple-api-stream/core)](https://www.npmjs.com/package/@simple-api-stream/core) | Core event interfaces (`StartDocumentSAEventInterface`, `EndDocumentSAEventInterface`, `ErrorSAEventInterface`, `CommentSAEventInterface`), parser interfaces (`SimpleApiParser`), and Fetch `Response` / `Request` helpers (`ResponseLike`, `responseToTextStream`, `responseToByteStream`, `ResponseStreamError`) |
| [`@simple-api-stream/json`](https://github.com/simple-api-stream/simple-api-stream/tree/main/packages/json) | [![npm](https://img.shields.io/npm/v/@simple-api-stream/json)](https://www.npmjs.com/package/@simple-api-stream/json) | Streaming JSON (**SAJ**) parser, object materializer, serializer, imperative builder, and `parseResponse` (including NDJSON / JSONL / RFC 7464 `json-seq` & JSONC) |
| [`@simple-api-stream/xml`](https://github.com/simple-api-stream/simple-api-stream/tree/main/packages/xml) | [![npm](https://img.shields.io/npm/v/@simple-api-stream/xml)](https://www.npmjs.com/package/@simple-api-stream/xml) | Streaming XML (**SAX**) parser, AST & DOM converters, serializer, imperative builder, `parseResponse`, and optional SAJ bridge (`@simple-api-stream/xml/json`) |
| [`@simple-api-stream/csv`](https://github.com/simple-api-stream/simple-api-stream/tree/main/packages/csv) | [![npm](https://img.shields.io/npm/v/@simple-api-stream/csv)](https://www.npmjs.com/package/@simple-api-stream/csv) | Streaming CSV (**SAC**) parser, row object converters, serializer, imperative builder, `parseResponse`, and optional SAJ bridge (`@simple-api-stream/csv/json`) |
| [`@simple-api-stream/toml`](https://github.com/simple-api-stream/simple-api-stream/tree/main/packages/toml) | [![npm](https://img.shields.io/npm/v/@simple-api-stream/toml)](https://www.npmjs.com/package/@simple-api-stream/toml) | Streaming TOML (**SAT**) parser, object converters, serializer, imperative builder, `parseResponse`, and optional SAJ bridge (`@simple-api-stream/toml/json`) |
| [`@simple-api-stream/ini`](https://github.com/simple-api-stream/simple-api-stream/tree/main/packages/ini) | [![npm](https://img.shields.io/npm/v/@simple-api-stream/ini)](https://www.npmjs.com/package/@simple-api-stream/ini) | Streaming INI (**SAI**) parser, object converters, serializer, imperative builder, `parseResponse`, and optional SAT/SAJ bridges (`@simple-api-stream/ini/toml`, `@simple-api-stream/ini/json`) |
| [`@simple-api-stream/yaml`](https://github.com/simple-api-stream/simple-api-stream/tree/main/packages/yaml) | [![npm](https://img.shields.io/npm/v/@simple-api-stream/yaml)](https://www.npmjs.com/package/@simple-api-stream/yaml) | Streaming YAML 1.2 (**SAY**) parser, object converters (with anchors/aliases & merge keys), serializer, imperative builder, `parseResponse`, and optional SAJ bridge (`@simple-api-stream/yaml/json`) |
| [`@simple-api-stream/sse`](https://github.com/simple-api-stream/simple-api-stream/tree/main/packages/sse) | [![npm](https://img.shields.io/npm/v/@simple-api-stream/sse)](https://www.npmjs.com/package/@simple-api-stream/sse) | Streaming Server-Sent Events (`text/event-stream`) parser, `SSEMessage` object converters, serializer, callback sink, imperative builder, `parseResponse`, and optional SAJ bridge (`@simple-api-stream/sse/json`) |
| [`@simple-api-stream/cbor`](https://github.com/simple-api-stream/simple-api-stream/tree/main/packages/cbor) | [![npm](https://img.shields.io/npm/v/@simple-api-stream/cbor)](https://www.npmjs.com/package/@simple-api-stream/cbor) | Streaming CBOR / CBOR-seq (**SACB**, RFC 8949 / RFC 8742) binary parser, object converters (with Date/BigInt & custom tags, `Map` support), serializer, imperative builder, `parseResponse`, and optional SAJ bridge (`@simple-api-stream/cbor/json`) |
| [`@simple-api-stream/msgpack`](https://github.com/simple-api-stream/simple-api-stream/tree/main/packages/msgpack) | [![npm](https://img.shields.io/npm/v/@simple-api-stream/msgpack)](https://www.npmjs.com/package/@simple-api-stream/msgpack) | Streaming MessagePack (**SAMP**) binary parser, object converters (with Timestamp & custom extensions, `Map` support), serializer, imperative builder, `parseResponse`, and optional SAJ bridge (`@simple-api-stream/msgpack/json`) |
| [`@simple-api-stream/multipart`](https://github.com/simple-api-stream/simple-api-stream/tree/main/packages/multipart) | [![npm](https://img.shields.io/npm/v/@simple-api-stream/multipart)](https://www.npmjs.com/package/@simple-api-stream/multipart) | Streaming multipart (RFC 2046 / RFC 7578) binary parser with pull-driven per-part `ReadableStream` bodies, `EventToResponse` / `ResponseToEvent` converters, `await using` (`AsyncDisposable`) support, serializer, imperative builder, and `parseResponse` |
| [`@simple-api-stream/bson`](https://github.com/simple-api-stream/simple-api-stream/tree/main/packages/bson) | [![npm](https://img.shields.io/npm/v/@simple-api-stream/bson)](https://www.npmjs.com/package/@simple-api-stream/bson) | Streaming BSON 1.1 (**SAB**) binary parser (with `multiple: true` for `.bson` dumps), object converters (with `BSONObjectId`, `BSONDecimal128`, `BSONBinary`, `BSONTimestamp`, etc.), serializer, imperative builder, `parseResponse`, and optional Extended JSON v2 bridge (`@simple-api-stream/bson/json`) |
| [`@simple-api-stream/protobuf`](https://github.com/simple-api-stream/simple-api-stream/tree/main/packages/protobuf) | [![npm](https://img.shields.io/npm/v/@simple-api-stream/protobuf)](https://www.npmjs.com/package/@simple-api-stream/protobuf) | Streaming Protocol Buffers wire-format (**SAPB**) binary parser (with `delimited: true` for varint length-prefixed streams), schema-less wire object converters, serializer, imperative builder, wire helpers (ZigZag, fixed32/64, packed), and `parseResponse` |
| [`@simple-api-stream/urlencoded`](https://github.com/simple-api-stream/simple-api-stream/tree/main/packages/urlencoded) | [![npm](https://img.shields.io/npm/v/@simple-api-stream/urlencoded)](https://www.npmjs.com/package/@simple-api-stream/urlencoded) | Streaming `application/x-www-form-urlencoded` (**SAU**) binary & text parsers (WHATWG URL Standard compliant), `[key, value]` / `URLSearchParams` / object converters, serializers, imperative builder, `parseResponse`, and optional SAJ bridge (`@simple-api-stream/urlencoded/json`) |
| [`@simple-api-stream/tar`](https://github.com/simple-api-stream/simple-api-stream/tree/main/packages/tar) | [![npm](https://img.shields.io/npm/v/@simple-api-stream/tar)](https://www.npmjs.com/package/@simple-api-stream/tar) | Streaming TAR (POSIX USTAR / PAX / GNU) binary parser & serializer with pull-driven per-entry `ReadableStream` bodies, `await using` (`AsyncDisposable`) cleanup, `TarEntry` / buffered converters, imperative builder, `normalizeTarPath`, and `parseResponse` with automatic `.tar.gz` decompression |

## ⚡ Quick Example

```ts
import { parseResponse } from "@simple-api-stream/json";

const response = await fetch("https://example.com/data.ndjson");
for await (const item of parseResponse(response)) {
  console.log(item);
}
```

Or compose the underlying Web Streams directly:

```ts
import {
  TextToEventTransformStream,
  EventToObjectTransformStream,
} from "@simple-api-stream/json";

const response = await fetch("https://example.com/data.json");
const objects = response.body!
  .pipeThrough(new TextDecoderStream())
  .pipeThrough(new TextToEventTransformStream())
  .pipeThrough(new EventToObjectTransformStream());

for await (const obj of objects) {
  console.log(obj);
}
```

## 🔗 Links

- **GitHub Repository**: [simple-api-stream/simple-api-stream](https://github.com/simple-api-stream/simple-api-stream) — full documentation, API reference, and usage examples
- **npm Organization**: [@simple-api-stream](https://www.npmjs.com/org/simple-api-stream) — published packages
- **GitHub Packages**: [simple-api-stream packages](https://github.com/orgs/simple-api-stream/packages) — GitHub Packages registry mirror

