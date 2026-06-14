# Chapter 39 — ABI

This chapter's content is included within Chapter 37 (Performance Engineering) under the 'ABI' section.

Key topics covered there:
- What ABI means: name mangling, calling conventions, object layout, vtable layout
- ABI-breaking changes: adding members, virtual functions, changing base class
- PIMPL idiom for ABI stability
- Symbol visibility control (`__attribute__((visibility("hidden")))`)
- `extern "C"` for stable plugin APIs and C interop
- CMake visibility flags: `-fvisibility=hidden`

See also Chapter 40 (Linking) for version scripts and shared library management.
