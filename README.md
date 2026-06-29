# buf is behind on built-in well-known types

Minimal reproduction showing that [`buf`](https://github.com/bufbuild/buf) bundles
an **outdated copy of the well-known type `google/protobuf/descriptor.proto`**.

The message `google.protobuf.FieldOptions.FeatureSupport` gained a `removal_error`
field (field number `5`) in newer protobuf releases. buf's bundled `descriptor.proto`
predates that addition, so any `.proto` that sets `removal_error` inside a
`feature_support { ... }` option fails to compile under buf — even though it
compiles fine with an up-to-date `protoc`.

## Files

- [`proto/feature_support_removal_error.proto`](proto/feature_support_removal_error.proto) —
  an Edition 2024 file defining a custom feature whose `feature_support` block sets
  `removal_error`.
- [`buf.yaml`](buf.yaml) — a minimal `v2` buf module.

## Reproduce

```console
$ buf --version
1.71.0

$ buf build
proto/feature_support_removal_error.proto:42:7:cannot resolve message field name for `google.protobuf.FieldOptions.FeatureSupport`
```

`buf build` (which does **not** run any lint rules) fails because buf cannot
resolve the `removal_error` field on its bundled `FeatureSupport` type.

## Expected

An up-to-date `protoc` accepts the file:

```console
$ protoc --version
libprotoc 35.1

$ protoc --proto_path=proto -o /dev/null proto/feature_support_removal_error.proto
$ echo $?
0
```

`removal_error` is a valid, standard field of
`google.protobuf.FieldOptions.FeatureSupport`. buf should ship the current
well-known type definitions so that valid feature definitions compile.

## Root cause

buf vendors its own copy of the well-known types. The bundled
`google/protobuf/descriptor.proto` is older than the protobuf release that added
`FeatureSupport.removal_error`, so the name cannot be resolved at build time.
