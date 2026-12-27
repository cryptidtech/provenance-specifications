# Multi-Key Specification
**Version: 0.0.1** \
**Status: Pre-draft** \
© 2024 Cryptid Technologies, Inc.

[![](https://img.shields.io/badge/made%20by-Cryptid%20Technologies-gold.svg?style=flat-square)][CRYPTID]
[![](https://img.shields.io/badge/project-provenance-purple.svg?style=flat-square)][PROVSPEC]
[![](https://img.shields.io/badge/project-multiformats-blue.svg?style=flat-square)][MULTIFORMATS]

This specification is subject to the [Community Specification License 1.0][COMMUNITYSPEC].

## Contents
1. [Foreword](#foreword)
2. [Introduction](#introduction)
    1. [Current Status](#current-status)
    2. [Normative References](#normative-references)
    3. [Terms and Definitions](#terms-and-definitions)
3. [Specification](#specification)
    1. [Key Comment](#key-comment)
    2. [Attributes](#attributes)
    3. [Secret Keys](#secret-keys)
    4. [Stateful Signature Keys](#stateful-signature-keys)
    5. [The BLAKE3-512 Rows](#the-blake3-512-rows)
    6. [The `pqc` Build Profile](#the-pqc-build-profile)
    7. [Payload Values](#payload-values)
4. [Examples](#examples)
    1. [An Encrypted EdDSA Secret Key](#an-encrypted-eddsa-secret-key)
    2. [A Secp256k1 Public Key](#a-secp256k1-public-key)

## [Foreword](#foreword)

Attention is drawn to the possibility that some of the elements of this
document may be the subject of patent rights. No party shall not be held
responsible for identifying any or all such patent rights.

Any trade name used in this document is information given for the convenience
of users and does not constitute an endorsement.

This document was prepared by Cryptid Technologies, Inc.

Known patent licensing exclusions are available in the specification’s
repository’s Notices.md file.

Any feedback or questions on this document should be directed to
[specifications repository][PROVSPEC].

THESE MATERIALS ARE PROVIDED “AS IS.” The Contributors and Licensees expressly
disclaim any warranties (express, implied, or otherwise), including implied
warranties of merchantability, non-infringement, fitness for a particular
purpose, or title, related to the materials.  The entire risk as to
implementing or otherwise using the materials is assumed by the implementer and
user. IN NO EVENT WILL THE CONTRIBUTORS OR LICENSEES BE LIABLE TO ANY OTHER
PARTY FOR LOST PROFITS OR ANY FORM OF INDIRECT, SPECIAL, INCIDENTAL, OR
CONSEQUENTIAL DAMAGES OF ANY CHARACTER FROM ANY CAUSES OF ACTION OF ANY KIND
WITH RESPECT TO THIS DELIVERABLE OR ITS GOVERNING AGREEMENT, WHETHER BASED ON
BREACH OF CONTRACT, TORT (INCLUDING NEGLIGENCE), OR OTHERWISE, AND WHETHER OR
NOT THE OTHER MEMBER HAS BEEN ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

## [Introduction](#introduction)

This specification outlines how to encode arbitrary cryptographic key material 
in a codec-agnostic way while also supporting codec-specific attribute read-
write and codec-specific cryptographic operations (e.g. encrypt, decrypt, key 
generation, key splitting, digital signature signing and verification). The 
serialization format is suitable for network messages as well as storage in 
block devices.

### [Current Status](#current-status)

This version of the Multi-Key specification defines attributes to support
unencrypted public keys and both encrypted and unencrypted secret keys. The
attributes also support storing the encrypted key cipher and key derivation
functions so that the encryption key can be recreated from a secret. There are
also attributes used to support threshold signing key splitting and
recombining, the tree depth of the stateful signature keys of
[Stateful Signature Keys](#stateful-signature-keys), the scheme policy
of the post-quantum build of [The `pqc` Build
Profile](#the-pqc-build-profile), and the structured payload values and
their two forms of [Payload Values](#payload-values).

### [Normative References](#normative-references)

This document refers to `varuint` encoded values throughout. The normative 
reference for which can be found in the [multiformats unsigned-varint
specification][MULTIFORMATSREADME].

This document also refers to `sigils` the identify a codec or data type. The 
normative reference for the list of sigils can be found in the [multiformats 
multicodecs table][MULTIFORMATSTABLE].

### [Terms and Definitions](#terms-and-definitions)

**Varuint**
: An unsigned integer variable encoded in a variable number bytes.

**Sigil**
: A constant value that maps to a codec or data type.

**Comment**
: A Multi-Key object contains a string that describes the key. This is
application specific.

**Attributes**
: Each Multi-Key object consists of a set of attributes identified by a
name/numerical value with an associated binary value. This is how the Multi-Key
supports all the different codec-specific data and use cases.

## [Specification](#specification)

The following diagram shows the overall structure of a Multi-Key. A Multi-Key
is identified by the `0x123a` sigil followed by a codec sigil, comment, and a
variable number of codec-specific attributes. The Multi-Key sigil is encoded as
a varuint `0xba24`.

```
multi-key
sigil         key comment
|                  |
v                  v
0xba24 <varuint> <comment> <attributes>
           ^                    ^
           |                    |
      key codec sigil       key attributes


<comment> ::= <varbytes>

                         variable number of attributes
                                       |
                            ______________________
                           /                      \
<attributes> ::= <varuint> N(<varuint>, <varbytes>)
                     ^           ^          ^
                    /           /           |
            count of      attribute     attribute
          attributes     identifier       value


<varbytes> ::= <varuint> N(OCTET)
                   ^        ^
                  /          \
          count of            variable number
            octets            of octets
```

The Multi-Key format is designed to support any kind of arbitrarily complex key
data in such a way that tools are able to know exactly how many octets are in
the Multi-Key object so that it can skip over it if they don't support the key
codec.

### [Key Comment](#key-comment)

By convention, every key has a comment that is easy to extract from the
Multi-Key data structure by any tool, even if they do not support a specific key
codec.

### [Attributes](#attributes)

Each Multi-Key consists of a set of attributes that are codec-specific and only
meaningful through codec-specific "views" on the attribute table. Currently the
list of defined attributes supports all of the use cases identified so far. The
design of the attribute store leaves room for new attributes in the future.
Please file an issue if you have a use case that requires a new attribute type.

**KeyIsEncrypted (0x00)**
: The value is a single boolean byte flag; true if the key data is encrypted.

**KeyData (0x01)**
: The value is the key data.

**CipherCodec (0x02)**
: The codec sigil specifying the encryption cipher used to encrypt the key data.

**CipherKeyLen (0x03)**
:  The number of octets in the key encryption key.

**CipherNonce (0x04)**
:  The nonce value for the key encryption cipher.

**KdfCodec (0x05)**
:  The codec sigil specifying the key encryption key derivation function.

**KdfSalt (0x06)**
: The salt value used in the key encryption key derivation function.

**KdfRounds (0x07)**
: The number of rounds used in the key encryption key derivation function.

**Threshold (0x08)**
: The number of threshold signature key shares needed to recreate the key.

**Limit (0x09)**
: The total number of shares in the split threshold singature key.

**ShareIdentifier (0x0a)**
: The identifer for a given threshold key share.

**ThresholdData (0x0b)**
: Threshold signing codec-specific data. This is typically use to store the 
accumulated key shares while gathring enough shares to recreate the key.

**DkgOwnerId (0x0c)**
: DKG: the VLAD bytes of the session owner.

**DkgParticipants (0x0d)**
: DKG: the CBOR-encoded list of participant VLADs.

**DkgThreshold (0x0e)**
: DKG: the t-of-n threshold value (u16 little-endian).

**DkgLimit (0x0f)**
: DKG: the t-of-n limit value (u16 little-endian).

**DkgGroupPublicKey (0x10)**
: DKG: the group public key bytes.

**DkgIdentifier (0x11)**
: DKG: this participant's frost-dkg identifier bytes.

**DkgSessionId (0x12)**
: DKG: the session UUID bytes.

**ShareVerifiers (0x13)**
: Feldman verifier commitment set for a verifiable key share (CBOR list of
group-element byte strings). Present on Feldman shares of split keys.

**ShareDual (0x14)**
: Secondary dual share for seed-based keys (Ed25519/X25519): the CBOR
encoding of the Feldman scalar share carried alongside the gf256 seed
share. Lets these keys mirror the ECC shares without losing exact restore.

**ThresholdGroupPublicKey (0x15)**
: Split (Shamir) threshold key: the group/combined BLS public key bytes.
This is the split-key analogue of `DkgGroupPublicKey`; it is stamped on a
controller Multi-Key so that the combined threshold signature can be
verified against the group public key.

**ThresholdParticipants (0x16)**
: Split (Shamir) threshold key: a CBOR-encoded map from share-identifier
bytes (the Shamir x-coordinate, exactly as stored in `ShareIdentifier`) to
a participant record carrying that participant's VLAD and its BLS public
key share v_i bytes.

**ThresholdMarkerSig (0x17)**
: Split (Shamir) threshold key: a Multi-Sig (signature) over the canonical
encoding of the marker bundle (group public key ‖ participants ‖ threshold
‖ limit), produced by the controller's signing key. Lets a verifier reject
a tampered marker before trusting it (defeats TSIG-1 marker forgery).

**ThresholdDisclosure (0x18)**
: Threshold disclosure mode, as one varuint octet: `0` is full, `1` is
partial, and `2` is full-confidential. An absent attribute means full.

**EncryptedThresholdMeta (0x19)**
: The AEAD-encrypted `ThresholdMetadata` CBOR blob. Present in the partial
and the full-confidential modes.

**ThresholdMetaCipher (0x1a)**
: The CBOR-encoded cipher info, the cipher codec and the nonce, that
decrypts `EncryptedThresholdMeta`.

**AlgorithmName (0x1b)**
: An algorithm name string for a non-standard key. Optional.

**KeyType (0x1c)**
: An arbitrary key type for a non-standard key. Optional.

**Depth (0x1d)**
: The depth of a Merkle-tree signature scheme, as one raw octet. The tree
holds 2^depth one-time leaves. The decoder cross-checks this value with
the depth octet that the key and the signature wire data carry.

### [Secret Keys](#secret-keys)

Secret keys are sensitive and should always be kept encrypted when at rest.
The attributes in the Multi-Key specify whether the key is encrypted and which
encryption method was used as well as the key derivation method and parameters.

The reference implementation encrypts a key through its cipher views, and the
encryption contract of the `chacha20` view binds the ciphertext to its
container:

- Every `encrypt` call draws a fresh 12-octet nonce from the system
  entropy, writes the nonce into the encrypted key output, and reuses
  no stored nonce. A key attribute whose nonce is missing or of the
  wrong length rejects at decrypt.
- The AEAD carries additional authenticated data: the domain tag of the
  encryption, the wire codec of the encrypted key, the cipher codec and
  key length, the nonce, and the KDF codec, salt, and rounds. Decrypt
  reconstructs the same data from the decoded attributes, so a re-rolled,
  truncated, or relocated ciphertext fails authentication, and a
  ciphertext that carries no bound attributes — the form the earlier
  releases wrote — fails authentication. There is no compatibility path
  and no fallback: the legacy encryption feature of the reference
  implementation is an inert alias of the current view, and
  unauthenticated ciphertext is never returned as if it were valid.
- The human-readable serializers refuse a key whose codec or attributes
  carry secret material: serializing a secret key through the readable
  forms rejects with a structured error. The explicit opt-in returns
  the readable secret form, and the binary forms keep their shapes.

This applies to both symmetric keys as well as the secret key part of a public
key pair.

### [Stateful Signature Keys](#stateful-signature-keys)

The XMSS keys, the Merkle-Lamport keys, and the plain
Lamport keys are stateful: every signature consumes one one-time leaf, and
an implementation that reuses a leaf
turns the second signature of that leaf into a forgery risk. A plain Lamport key carries exactly one leaf: the first signature
spends it, and a persisted spent key rejects the next advance. This
specification carries the tree's state in two places for the tree keys:
the `Depth` attribute of [Attributes](#attributes) carries the tree
depth, and the key state on the wire carries the next leaf index. The
decoder rejects a key whose attribute depth and wire depth disagree.

The signing rules of a stateful key:

- A plain `sign` call rejects with `Error::UnsupportedAlgorithm`. The
  reference implementation refuses every stateful key — the plain
  Lamport keys included — on that path: a signature of a leaf whose
  advanced state the caller did not persist is a replay risk, so the
  path that returns a signature and no state stays closed.
- `sign_advance` is the only signing path of a stateful key. It signs
  with the next unused leaf, and it returns the signature together with
  the advanced key. The signature carries the `Depth` attribute of the
  tree, and the signer MUST persist the advanced key before it releases
  the signature.
- A spent key, one whose next leaf index has reached the capacity of
  its tree, rejects with `SignError::SpentSigningKey` instead of a
  signature. A depth-1 Merkle-Lamport key carries exactly two one-time
  leaves: the first sign consumes leaf `0`, the second consumes leaf
  `1`, and a third sign rejects.
- A private-key share of a split Merkle-Lamport key is itself stateful.
  The share signs its next leaf, at the leaf index its state carries,
  and it returns the signature share together with the share state of
  the advanced next leaf index. The caller persists that state the same
  way, and a spent share rejects with the same structured error.
- A stateful secret MUST NOT be cloned before `sign_advance`: a clone
  is an independent key whose leaf state forks, and reusing an
  already-consumed leaf across the fork is the exact leaf reuse the
  spent-state refusal exists to prevent.

### [The BLAKE3-512 Rows](#the-blake3-512-rows)

The multicodec table carries the BLAKE3-512 rows of the Lamport and
the Merkle-Lamport families:

| Value | Sigil |
|-------|-------|
| the Lamport BLAKE3-512 public key | `0x1a1f` |
| the Lamport BLAKE3-512 private key | `0x1a2f` |
| the Lamport BLAKE3-512 private-key share | `0x1a3f` |
| the Lamport BLAKE3-512 signature | `0x1a4f` |
| the Lamport BLAKE3-512 signature share | `0x1a5f` |
| the Merkle-Lamport BLAKE3-512 public key | `0x1a6f` |
| the Merkle-Lamport BLAKE3-512 private key | `0x1a7f` |
| the Merkle-Lamport BLAKE3-512 private-key share | `0x1a8f` |
| the Merkle-Lamport BLAKE3-512 signature | `0x1a9f` |
| the Merkle-Lamport BLAKE3-512 signature share | `0x1aaf` |

BLAKE3-512 is a 64-octet digest. The key shares of the rows split with
Shamir over the galois field of 256 elements. The `signature_codec`
mapping of the reference implementation returns for every private-key
codec of a row the signature codec of the same row, and for every
private-key share the signature share of the same row.

The Merkle-Lamport BLAKE3-512 rows at depth 1 are the standing key
suite of the canonical genesis of the provenance-log specification in
the standard build; a `fips` build mints the same keys of the
Merkle-Lamport SHA2-512 rows.

### [The `pqc` Build Profile](#the-pqc-build-profile)

The `pqc` build profile forwards to the `pqc` feature of the
`multi-hash` crate, so a `pqc` build of every crate that follows the
multi-* family agrees on the digest policy. The profile rejects these
codecs on key generation and on every view dispatch, with the
`AttributesError::UnsupportedCodec` error that carries the codec:

- the classical schemes: Ed25519, X25519, secp256k1, the NIST curves,
  RSA, and BLS12-381 with its key shares
- every classical and post-quantum hybrid signature scheme, and every
  classical and post-quantum hybrid KEM: the X25519 hybrids with
  SNTRUP761, ML-KEM-768, Classic McEliece 348864, and FrodoKEM-640 in
  its AES and SHAKE forms
- the 256-bit rows of the Lamport and the Merkle-Lamport families
- the SHAKE128 rows
- every XMSS row: every XMSS codec hashes with SHA2-256

The post-quantum schemes and the 384/512-bit rows of the Lamport and
Merkle-Lamport families stay, the BLAKE3-512 rows of [The BLAKE3-512
Rows](#the-blake3-512-rows) with them. The generic key-generation list
is empty in a `pqc` build, because every codec of that list is
classical; the post-quantum key codecs live in their own family lists.
A `pqc` build of this crate and a `pqc` build of the Multi-Sig
specification exclude the same codecs, so keys and signatures agree on
the scheme policy.

### [Payload Values](#payload-values)

Six structured payload values ride the attributes and the payloads of a
Multi-Key, and six multicodec sigils of the [multicodec
table][MULTIFORMATSTABLE] name them:

| Value | Where it rides | Sigil |
|-------|----------------|-------|
| `ThresholdParticipant` | a participant record | `0xd04034` |
| the marker participant registry | the `ThresholdParticipants` attribute | `0xd04035` |
| the share `Scheme` | a share payload field | `0xd04036` |
| the Feldman dual payload | the `ShareDual` attribute of a seed-share key, or inside a seed-share payload | `0xd04037` |
| the share payload | the `KeyData` attribute of a `KeySplitShare` key | `0xd04038` |
| `ThresholdData` | the `ThresholdData` attribute | `0xd04039` |

Every payload value carries one BARE body: the bytes that its schema of
the `schemas/vbare/` folder of the reference implementation writes. The
schema folder holds `multikey`, `nonce`, `threshold_participant`,
`threshold_participants`, `keysplit_scheme`, `keysplit_dual_payload`,
`keysplit_share_payload`, and `bls12_381_key_threshold_data`, each at
`v1.bare`. The wire carries the body in one of two wrappers:

- The **multiformats payload form** is the sigil as one varuint, the body
  size as one varuint, and then the body.
- The **VBARE payload form** is one sealed message of the schema: the
  schema version as one little-endian two-octet field, and the body
  behind it. The sealed form of a standalone payload value is behind its
  `seal` and `open` methods.

A decoder accepts both payload forms: a VBARE payload starts with the
version header `01 00`, and a multiformats payload starts with a sigil
varuint whose first octet is `0x80` or more, because every sigil is
`0xd04034` or more. In the reference build with the `vbare` feature and
no `multiformats` feature, the sealed form is the one payload form, and
the encoders wrap every payload attribute sealed. In every other build
the encoders wrap the multiformats payload form, and the sealed form
stays available through the sealed encoders.

Four of the payloads carry a Multi-Key attribute. The registry carries the
`ThresholdParticipants` attribute, the share payload carries the `KeyData`
attribute of a `KeySplitShare` key, the BLS share collection carries the
`ThresholdData` attribute, and the dual payload carries the `ShareDual`
attribute of a `KeySplitShare` key in the multiformats form. The
participant record and the scheme carry no attribute of their own: the
participant record rides the entries of the registry attribute body, and
the scheme rides the scheme field of the share payload body, in the same
bytes in either outer form.

## [Examples](#examples)

### [An Encrypted EdDSA Secret Key](#an-encrypted-eddsa-secret-key)

This example shows how a Multi-Key stores an EdDSA private key encrypted using
the ChaCha20-Poly1305 AEAD symmetric encryption algorithm using a key derived
using the Bcrypt PBKDF function with 10 rounds and a 32-byte salt value:

```
ba 24               -- varuint, multi-key sigil (0x123a)
80 26               -- varuint, Ed25519 private key codec (0x1300)
08                  -- varuint, length of comment 
  "test key"        -- 8 octets of UTF-8 comment data
08                  -- varuint, 8 attributes
  00                -- varuint, AttrId::KeyIsEncrypted
    01              -- varuint, attribute length
      01            -- true, it is encrypted!
  01                -- varuint, AttrId::KeyData
    30              -- varuint, attribute length (48 octets)
      [48 octets]   -- ciphertext
  02                -- varuint, AttrId::CipherCodec
    03              -- varuint, attribute length
      80 c0 02      -- varuint, ChaCha20-Poly1305 codec (0xa000)
  03                -- varuint, AttrId::CipherKeyLen
    01              -- varuint, attribute length
      20            -- 32 byte key length
  04                -- varuint, AttrId::CipherNonce
    0c              -- varuint, attribute length
      [12 octets]   -- nonce
  05                -- varuint, AttrId::KdfCodec
    03              -- varuint, attribute length
      8d a0 03      -- varuint, Bcrypt KDF codec
  06                -- varuint, AttrId::KdfSalt
    20              -- varuint, attribute length (32 octets)
      [32 octets]   -- salt
  07                -- varuint, AttrId::KdfRounds
    01              -- varuint, attribute length
      0a            -- varuint, 10 kdf rounds
```

In this example the encoding starts off with the Multi-Key sigil (`0xba24`)
followed by the varuint codec value for an EdDSA private key (`0x8026`).
Following that there is the key comment encoded as varbytes with a varuint 
length value followed by that number of octets of UTF-8 string data; in this 
case `"test key"`. The rest of the encoded Multi-Key is the list of attributes.
All attributes are optional. Each attribute has an attribute ID followed by the
varuint encoded length of the attribute data followed by the octets of
attribute data. In this case of an encrypted EdDSA secret key, there are
attributes for the flag showing it is encrypted, the encrypted key bytes, the
encryption codec, the encryption key length, the nonce length, the nonce data,
the kdf codec, the kdf salt length, the kdf salt, and the kdf rounds.

### [A Secp256k1 Public Key](#a-secp256k1-public-key)

This example shows how a Multi-Key encodes an secp256k1 public key.

```
ba 24               -- varuint, multi-key sigil  (0x123a)
e7 01               -- varuint, secp256k1 public key codec (0xe7)
08                  -- varuint, length of comment
  "test key"        -- 8 octets of UTF-8 comment data
01                  -- varuint, 1 attribute
  01                -- varuint, AttrId::KeyData
    21              -- varuint, attribute length (33 octets)
      [33 octets]   -- key data
```

In this example the encoding starts off with the Multi-Key sigil (`0xba24`)
followed by the varuint encoded codec value for an secp256k1 public key
(`0xe701`). Following that is 8 octets of UTF-8 comment data and the varuint 
encoded number of attributes in the attributes table. In this case there is 
only one attrbute, the key data itself which is encoded as the varuint 
encoded `KeyData` attribute ID, followed by the varuint encoded attribute
length (33 octets), and the 33 octets of key data.

[CRYPTID]: https://cryptid.tech/
[PROVSPEC]: https://github.com/cryptidtech/provenance-specifications/
[MULTIFORMATS]: https://github.com/multiformats/multiformats/
[COMMUNITYSPEC]: https://github.com/CommunitySpecification/1.0
[MULTIFORMATSREADME]: https://github.com/multiformats/unsigned-varint/blob/master/README.md
[MULTIFORMATSTABLE]: https://github.com/multiformats/multicodecs/blob/master/table.csv
