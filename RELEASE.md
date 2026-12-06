# liboqs-cpp version 0.17.0 (draft)

---

## About

The **Open Quantum Safe (OQS) project** has the goal of developing and
prototyping quantum-resistant cryptography. More information on OQS can be
found on our website https://openquantumsafe.org/ and on GitHub at
https://github.com/open-quantum-safe/.

**liboqs** is an open source C library for quantum-resistant cryptographic
algorithms. See more about liboqs at
[https://github.com/open-quantum-safe/liboqs/](https://github.com/open-quantum-safe/liboqs/),
including a list of supported algorithms.

**liboqs-cpp** is an open source C++ wrapper for the liboqs C library for
quantum-resistant cryptographic algorithms. Details about liboqs-cpp can be
found in
[README.md](https://github.com/open-quantum-safe/liboqs-cpp/blob/main/README.md).
See in particular limitations on intended use.

---

## Release notes

This draft release targets liboqs 0.17.0. The release date is pending. Its
planned GitHub release page is
https://github.com/open-quantum-safe/liboqs-cpp/releases/tag/0.17.0.

---

## What's New

For a list of changes since liboqs-cpp 0.12.0, see
[CHANGES.md](https://github.com/open-quantum-safe/liboqs-cpp/blob/main/CHANGES.md).

The private data layout of `oqs::KeyEncapsulation` and `oqs::Signature` changed
in this release. Rebuild applications that include `<oqs_cpp.hpp>`.
