# Multi-Sig Specification
**Version: 0.0.1** \
**Status: Pre-draft** \
© 2024 Cryptid Technologies, Inc.

[![](https://img.shields.io/badge/made%20by-Cryptid%20Technologies-gold.svg?style=flat-square)][0]
[![](https://img.shields.io/badge/project-provenance-purple.svg?style=flat-square)][1]
[![](https://img.shields.io/badge/project-multiformats-blue.svg?style=flat-square)][2]

This specification is subject to the [Community Specification License 1.0][3].

## Contents
1. [Foreword](#foreword)
2. [Introduction](#introduction)
    1. [Current Status](#current-status)
    2. [Normative References](#normative-references)
    3. [Terms and Definitions](#terms-and-definitions)
3. [Specification](#specification)
    1. [Signature Message](#signature-message)
    2. [Attributes](#attributes)
    3. [Payload Values](#payload-values)
    4. [Supported Signature Codecs](#supported-signature-codecs)
    5. [The `pqc` Build Profile](#the-pqc-build-profile)
4. [Examples](#examples)
    1. [An EdDSA Multi-Sig](#an-eddsa-multi-sig)
    2. [A BLS12-381 G1 Multi-Sig Share](#a-bls12-381-g1-multi-sig-share)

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
[specifications repository][1].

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

This specification outlines how to encode arbitrary digital signatures data in 
a codec-agnostic way while also supporting codec-specific attribute read-write 
and codec-specific cryptographic operations. Digital signatures are created 
from Multi-Key values and data to be signed.

### [Current Status](#current-status)

This version of the Multi-Sig specification defines attributes for signature
data, payload encoding, and threshold signature shares, and defines the two
payload forms of [Payload Values](#payload-values). It names the signature
codecs the reference implementation dispatches, and the `pqc` build profile
that narrows the lists.

### [Normative References](#normative-references)

This document refers to `varuint` encoded values throughout. The normative 
reference for which can be found in the [multiformats unsigned-varint
specification][4].

This document also refers to `sigils` the identify a codec or data type. The 
normative reference for the list of sigils can be found in the [multiformats 
multicodecs table][5].

### [Terms and Definitions](#terms-and-definitions)

**Varuint**
: An unsigned integer variable encoded in a variable number bytes.

**Sigil**
: A constant value that maps to a codec or data type.

**Attributes**
: Each Multi-Sig object consists of a set of attributes identified by a
name/numerical value with an associated binary value. This is how the Multi-Key
supports all the different codec-specific data and use cases.

## [Specification](#specification)

The following diagram explains the overall structure of a Multi-Sig. A Multi-Sig
is identified by the `0x1239` sigil followed by a key codec sigil, message, and
a variable number of codec-specific attributes. The sigil is encoded as a
varuint `0xb924`.

```
signing codec sigil     signature attributes
         |                     |
         v                     v
0xb924 <varuint> <message> <attributes>
^                  ^
|                  |
multi-sig    optional combined
sigil       signature message

<message> ::= <varbytes>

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

The Multi-Sig format allows tools that don't recognize the signing codec--or any
of this format other than varuint and varbytes--to know how many octets are in
the Multi-Sig data object and skip over it. This format is also designed to
support any kind of digital signature, even signatures with multiple signature
payloads such as threshold signatures. This also supports building combined
signatures that contain the signed data in the `message` part of the signature.

### [Signature Message](#signature-message)

In a Multi-Sig object, the message is optional. When present, the Multi-Sig is 
called a "combined" signature. When it isn't present, this is a "detached" 
signature. Either way the message that is signed, as well as the verifying
Multi-Key, are required to verify the validity of a Multi-Sig signature.

### [Attributes](#attributes)

**SigData (0x00)**
: The signature data.

**PayloadEncoding (0x01)**
: The sigil specifying the encoding of the signed message.

**Scheme (0x02)**
: The threshold signing scheme.

**Threshold (0x03)**
: The minimum number of signature shares required to reconstruct the
signature.

**Limit (0x04)**
: The total number of shares for a threshold signature.

**ShareIdentifier (0x05)**
: The identifier for the signature share.

**ThresholdData (0x06)**
: Codec-specific threshold signature data. This is typically used to
accumulate threshold signature shares.

**ThresholdDisclosure (0x07)**
: Threshold disclosure mode, as one varuint octet: `0` is full, `1` is
partial, and `2` is full-confidential. An absent attribute means full.

**EncryptedThresholdMeta (0x08)**
: The AEAD-encrypted `ThresholdMetadata` CBOR blob. Present in the partial
and the full-confidential modes.

**ThresholdMetaCipher (0x09)**
: The CBOR-encoded cipher info, the cipher codec and the nonce, that
decrypts `EncryptedThresholdMeta`.

**SigIndex (0x0a)**
: The XMSS leaf index for a stateful signature scheme, as four octets in
big-endian order.

**Depth (0x0b)**
: The depth of a Merkle-tree signature scheme, as one raw octet. The tree
holds 2^depth one-time leaves. The decoder cross-checks this value with
the depth octet that the signature wire data carries.

### [Payload Values](#payload-values)

Four structured payload values ride the attributes and the payloads of a
Multi-Sig, and four multicodec sigils of the [multicodec table][5] name
them:

| Value | Where it rides | Sigil |
|-------|----------------|-------|
| `ThresholdMetadata` | the AEAD plaintext of `EncryptedThresholdMeta` | `0xd04030` |
| `ThresholdMetaCipher` | the `ThresholdMetaCipher` attribute | `0xd04031` |
| `ThresholdDisclosure` | the `ThresholdDisclosure` attribute | `0xd04032` |
| `ThresholdData` | the `ThresholdData` attribute | `0xd04033` |

Every payload value carries one BARE body: the bytes that its schema of
the `schemas/vbare/` folder of the reference implementation writes. The
schema folder holds `multisig`, `threshold_data`, `threshold_disclosure`,
`threshold_meta_cipher`, and `threshold_metadata`, each at `v1.bare`. The
wire carries the body in one of two wrappers:

- The **multiformats payload form** is the sigil as one varuint, the body
  size as one varuint, and then the body.
- The **VBARE payload form** is one sealed message of the schema: the
  schema version as one little-endian two-octet field, and the body
  behind it. The sealed form of a standalone payload value is behind its
  `seal` and `open` methods.

A decoder accepts both payload forms: a VBARE payload starts with the
version header `01 00`, and a multiformats payload starts with a sigil
varuint whose first octet is `0x80` or more, because every sigil is
`0xd04030` or more. In the reference build with the `vbare` feature and
no `multiformats` feature, the sealed form is the one payload form, and
the encoders wrap every payload attribute sealed. In every other build
the encoders wrap the multiformats payload form, and the sealed form
stays available through the sealed encoders.

The `Multisig` type of the `multisig` schema carries one BARE message:
the codec varuint, the message as one data field, and the attribute
table as a map from the attribute value to the attribute data.

### [Supported Signature Codecs](#supported-signature-codecs)

The reference implementation dispatches a signature codec from one of
two lists: the list of signature codecs, and the list of signature
share codecs. The list of signature codecs carries:

- the post-quantum signature schemes: SLH-DSA, ML-DSA, FN-DSA, and MAYO
- the elliptic-curve and the RSA schemes: EdDSA, ECDSA, RS256, and the
  BLS12-381 G1 and G2 rows
- the classical and post-quantum hybrids: Ed25519 coupled to MAYO,
  ML-DSA, and FN-DSA, and BLS12-381 G1 coupled to ML-DSA, FN-DSA, and
  MAYO
- the hash-based schemes: the XMSS rows, which hash with SHA2-256, and
  the Lamport and the Merkle-Lamport rows of the multicodec table

The list of signature share codecs carries the BLS12-381 G1 and G2
share rows and the Merkle-Lamport signature share rows.

The multicodec table carries four BLAKE3-512 rows of the Lamport and
Merkle-Lamport families, with these values:

| Value | Sigil |
|-------|-------|
| the Lamport BLAKE3-512 signature | `0x1a4f` |
| the Lamport BLAKE3-512 signature share | `0x1a5f` |
| the Merkle-Lamport BLAKE3-512 signature | `0x1a9f` |
| the Merkle-Lamport BLAKE3-512 signature share | `0x1aaf` |

No default build carries any of the four rows in either list: the
BLAKE3-512 rows are dispatched only by the lists of the `pqc`
profile. In a `pqc` build, the signature list carries the signature
rows `0x1a4f` and `0x1a9f`, and the share list carries the share row
`0x1aaf`. The share row `0x1a5f` is dispatched only too, and it rides
no list in any build: the share dispatch of the Lamport view accepts
its codec, and no signature share list carries it.

BLAKE3-512 signs a 64-octet digest. A signature that rides a
Merkle-Lamport codec carries its tree depth in the `Depth` attribute of
[Attributes](#attributes), and the signature wire data carries the same
depth octet behind the codec, which the decoder cross-checks.

### [The `pqc` Build Profile](#the-pqc-build-profile)

The `pqc` build profile forwards to the `pqc` feature of the
`multi-hash` crate, so a `pqc` build of every crate that follows the
multi-* family agrees on the digest policy. In a `pqc` build the two
lists narrow, and a build or a dispatch of a codec outside them rejects
with the `AttributesError::UnsupportedCodec` error, whose value carries
the codec:

- the signature list carries the post-quantum signature schemes and, of
  the hash-based families, the 384/512-bit rows of the Lamport and the
  Merkle-Lamport families, with the BLAKE3-512 rows among them
- the share list carries only the Merkle-Lamport signature share rows
  of those families
- the classical schemes, the hybrids, the BLS12-381 rows, the XMSS
  rows, the 256-bit rows, and the SHAKE128 rows leave both lists

## [Examples](#examples)

### [An EdDSA Multi-Sig](#an-eddsa-multi-sig)

This example shows how a Multi-Sig stores an EdDSA digital signature:

```
b9 24               -- varuint, Multi-Sig sigil (0x1239)
83 a6 c0 06         -- varuint, EddsaMsig codec (0xd01303)
00                  -- varuint, message length (0), detached signature
01                  -- varuint, number of attributes
  00                -- varuint, AttrId::SigData
    40              -- varuint, attribute length (64 octets)
      [64 octets]   -- signature data
```

### [A BLS12-381 G1 Multi-Sig Share](#a-bls12-381-g1-multi-sig-share)

This examples shows how a Multsig with a BLS12-381 G1 signature share is
encoded:

```
b9 24               -- varuint, Multi-Sig sigil (0x1239)
84 a6 c0 06         -- varuint, Bls12381G1ShareMsig sigil (0xd01304)
00                  -- varuint, message length (0), detached signature
05                  -- varuint, number of attributes
  00                -- varuint, AttrId::SigData
    30              -- varuint, attribute length (48 octets)
      [48 octets]   -- signature data
  02                -- varuint, AttrId::Scheme
    01              -- varuint, attribute length
      [02]          -- varuint, Bls proof-of-possession
  03                -- varuint, AttrId::Threshold
    01              -- varuint, attribute length
      [03]          -- varuint, 3 shares needed to reconstruct the signature
  04                -- varuint, AttrId::Limit
    01              -- varuint, length of attribute
      [04]          -- varuint, 4 shares total
  05                -- varuint, AttrId::ShareIdentifier
    01              -- varuint, length of attribute
      [01]          -- varuint, share number 1
```

[0]: https://cryptid.tech
[1]: https://github.com/cryptidtech/provenance-specifications/
[2]: https://github.com/multiformats/multiformats
[3]: https://github.com/CommunitySpecification/1.0
[4]: https://github.com/multiformats/unsigned-varint
[5]: https://github.com/multiformats/multicodecs/blob/master/table.csv
