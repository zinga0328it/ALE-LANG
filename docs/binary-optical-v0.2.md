# ALE-LANG v0.2 — binary semantic encoding proposal

Preferred research direction: pack semantic opcodes into 4-bit nibbles, with a shared versioned vocabulary of up to 16 codes. Example: greeting=0, status query=1; packed byte 0x01 (high nibble first). The example phrase `Ciao, come stai?` occupies 16 UTF-8 bytes; mathematical notation `Φ ?Ψ` occupies 6 bytes; previous byte-per-opcode encoding uses 2 bytes; proposed packed payload uses 1 byte (93.75% reduction versus the example text, excluding all overhead). This is a theoretical payload comparison, not a measured system-wide gain.

Store raw bytes in `.ale` files, not ASCII bit strings. Define framing, message length or padding, dictionary version, reserved extension codes, unknown-code handling, authentication and integrity. A 4-bit vocabulary is limited; benchmark realistic messages and extension overhead against existing codecs.

Lean 4: prove pack/unpack roundtrip for two 4-bit values, then sequence framing and semantic preservation. Earlier byte-per-opcode prototype compiled successfully on ALE; nibble packing has not yet been tested. Rust implements codec and file I/O.

Optical roadmap: software simulation first, then optional microcontroller/FPGA accelerator (ALE-CHIP), optical transceiver and fiber transport (ALE-PHOTON), finally secure tunnel. Optical signals are converted to electrical/digital data for storage; no literal light is stored in files. Existing optical modulation is not a new invention. No hardware purchase or tunnel configuration yet.
