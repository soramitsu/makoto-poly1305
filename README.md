# Poly1305 for Makoto

This Apache-2.0 Kamotsu library computes a Poly1305 tag with a 32-byte one-time key. Start with `new`, feed each initialized prefix to `update` and read the 16-byte tag using `finish`. An empty message returns the key’s additive pad. Finalization supports incomplete blocks and leaves the original streaming state available. Each independent message requires its own one-time key. A caller’s own function that takes a `Mac` and passes it on needs `requires poly1305::well_formed(state)`, which `new` establishes and `update` keeps.

The portable implementation clamps the multiplier and uses five 26-bit limbs modulo 2¹³⁰ − 5. Run `kamotsu --package . test --native` for the multipart RFC 8439 vector and rejected-length checks. The [RustCrypto comparison](https://github.com/soramitsu/makoto-chacha20poly1305/tree/main/conformance) checks tags against poly1305 0.9.1 for inputs through the SoraNet record limit.
