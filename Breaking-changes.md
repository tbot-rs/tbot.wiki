Even though `tbot` follows [semantic versioning][semver] and [RFC 1105]
in general, there are several breaking changes we don't consider as needing
a major version bump.

[semver]: https://semver.org
[rfc 1105]: https://github.com/rust-lang/rfcs/blob/master/text/1105-api-evolution.md

## Upstream breaking changes

If Telegram releases a new API version which causes a breaking change in a
backwards-incompatible way, we won't do a major version bump — your current code
is likely not to work properly anyway.

## Cases covered by the unstable [`#[non_exhaustive]`][non_exhaustive] attribute

Many types need to be annotated with the [`#[non_exhaustive]`][non_exhaustive]
attribute. However, since it's not stable yet, these types are only marked for
future annotation as `// todo: #[non_exhaustive]`. We don't consider adding new
fields/variants to these types as breaking changes.

[non_exhaustive]: https://github.com/rust-lang/rust/issues/44109
