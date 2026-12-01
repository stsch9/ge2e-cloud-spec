# ge2e-cloud-spec <!-- omit from toc -->

**WARNING**: This is just a PoC. This document is not a formal, implementation-independent specification: it describes a concrete design based on specific products and tools (e.g. OpenBao/Vault, age, OpenSSH, S3, bbolt). A formal specification would define the required properties abstractly (e.g. "monotonic counter with check-and-set" instead of OpenBao KV v2).

## Table of Contents <!-- omit from toc -->

<!-- Automatically updated on save by the VS Code extension "Markdown All in One" (command: "Markdown All in One: Create/Update Table of Contents"). -->

- [Overview](#overview)
- [Features](#features)
- [Design](#design)
  - [Terms](#terms)
  - [Trust Model](#trust-model)
  - [Why OpenBao? Rollback Protection](#why-openbao-rollback-protection)
  - [Membership Model](#membership-model)
  - [Client](#client)
  - [Cryptography](#cryptography)
    - [Primitives](#primitives)
    - [Metadata Encryption](#metadata-encryption)
    - [File Encryption](#file-encryption)
    - [Key Distribution](#key-distribution)
    - [Key Rotation](#key-rotation)
    - [Age Recipients and Sign Keys](#age-recipients-and-sign-keys)
    - [Rescue Key](#rescue-key)
    - [Post Quantum](#post-quantum)
  - [API Server](#api-server)
    - [Data Model](#data-model)
    - [Determining the Current Version](#determining-the-current-version)
    - [Upload Authorization](#upload-authorization)
    - [Commit by the API Server](#commit-by-the-api-server)
    - [Consistency for Concurrent Changes](#consistency-for-concurrent-changes)
    - [Public Key for the Storage](#public-key-for-the-storage)
    - [Download](#download)
  - [Integrity and Freshness of the Data Room Metadata](#integrity-and-freshness-of-the-data-room-metadata)
    - [Building Blocks](#building-blocks)
    - [Finding Data Rooms](#finding-data-rooms)
    - [Flow](#flow)
    - [Epochs](#epochs)
    - [Properties and Limitations](#properties-and-limitations)
  - [Storage](#storage)
- [How it works](#how-it-works)
  - [Dataroom creation](#dataroom-creation)
  - [File upload](#file-upload)
  - [File download](#file-download)
  - [File deletion](#file-deletion)
  - [List files](#list-files)
  - [List Members](#list-members)
  - [Change group members](#change-group-members)
- [Security Considerations](#security-considerations)
  - [Shared HTTP Message Signatures Key](#shared-http-message-signatures-key)
  - [Accountability](#accountability)
  - [Removing Members](#removing-members)
  - [Membership Management](#membership-management)
  - [Sign Keys and CA](#sign-keys-and-ca)
  - [OpenBao as Trust Anchor](#openbao-as-trust-anchor)
  - [Malicious API Server and Storage](#malicious-api-server-and-storage)
  - [Metadata Leakage](#metadata-leakage)
  - [Rescue Key](#rescue-key-1)
- [Extension: Epoch Verification by the Clients](#extension-epoch-verification-by-the-clients)
  - [Attack](#attack)
  - [Predecessor Rule at Epoch Boundaries](#predecessor-rule-at-epoch-boundaries)
  - [Problem 1: Verification without Decryption](#problem-1-verification-without-decryption)
  - [Problem 2: User Removed and Re-added](#problem-2-user-removed-and-re-added)
- [License](#license)
- [Contributing](#contributing)

## Overview

`ge2e-cloud` is a project for storing data on untrusted storage and sharing it with other people. In addition, none of the metadata is stored in plain text on the server. Client-side encryption is therefore a necessary feature, but not the only one. The secure distribution of the keys is a much greater challenge (see [E2EE Storage Done Right](https://securitycryptographywhatever.com/2025/05/19/e2ee-storage/)). It should be possible to change the group of people who have access to the files at any time. This means
- When a user is added to the group, that user should be granted access to all files quickly.
- If a person is removed from the group, a rekey should be performed as efficiently as possible.
- Group members can prove to the server that they have access to all current keys (e.g. file keys), particularly if they wish to re-encrypt the file keys (e.g. if a member is removed from the group).
- The distribution of keys is controlled completely by the group members.

This is a difference to many other cloud storage providers. However, the administration of larger groups can become complex. This is where protocols such as MLS, which ensures the agreement and distribution of a shared key, would be of greater benefit:

> The core functionality of MLS is continuous group authenticated key exchange (AKE). As with other authenticated key exchange protocols (such as TLS), the participants in the protocol agree on a common secret value, and each participant can verify the identity of the other participants. That secret can then be used to protect messages sent from one participant in the group to the other participants using the MLS framing layer or can be exported for use with other protocols. ...

This is a simple, lightweight project; if you're looking for a more advanced solution, you can check out the [Encrypted Spaces](https://github.com/encrypted-spaces/prototype) project, for example. It has many more security features, such as authenticated data structures, and also takes misbehaving users into account. We mainly focus only on misbehaving servers with regard to **confidentiality and integrity**. Availability and access control for the encrypted data, on the other hand, still depend on the API server and the storage (see [Trust Model](#trust-model)). Users must trust each other. Collusion between a removed user and the API server is not covered by the base design (see [Extension: Epoch Verification by the Clients](#extension-epoch-verification-by-the-clients)).
Another goal is to use existing software as much as possible, e.g. OpenBao/Vault, age, SSH, S3 storage, etc.

## Features

- **End-to-End Encryption**: Files are encrypted using the [age](https://github.com/FiloSottile/age) encryption tool
- **Post Quantum Cryptography**
- **Data Rooms**: Organize files into logical data rooms
- **File Sharing**: Share files with all members of a data room
- **Zero Knowledge**: Do not trust the storage server or the metadata store.

## Design

The clients store all metadata of a data room in a single file, sign it with the user's personal sign key and encrypt it for all members of the data room before this metadata file is stored on the API server. The files in the data room are stored encrypted in a separate storage (e.g. S3). Which version of the metadata file is current is recorded by the API server in OpenBao/Vault using check-and-set, and verified by the clients directly in OpenBao.

```mermaid
graph LR
    Client(("💻 Client"))
    APIServer{{⚙️ API Server}}
    Storage[("💾 Storage")]
    OpenBao[["🔐 OpenBao / Vault"]]

    Client -->|Metadata<br/>Store/Retrieve| APIServer
    Client -->|Files<br/>Store/Retrieve| Storage
    Client -->|Login, invitations<br/>read head and epoch| OpenBao
    APIServer -->|Head and epoch<br/>read/write cas| OpenBao
    Storage -.->|Public key HTTP-Sig| APIServer
```

OpenBao (or HashiCorp Vault) is the trust anchor for the **freshness** and ordering of the Data Room Metadata and must be operated separately from the API server and the storage. Only the API server may write the head and epoch; the clients read them and use them to verify the data delivered by the API server. **Integrity** is ensured by the users' signatures (see [Integrity and Freshness of the Data Room Metadata](#integrity-and-freshness-of-the-data-room-metadata)). Dashed arrows indicate server-side, read-only queries.

### Terms

- **Data Room**: All files available to a specific group are stored in a so-called Data Room.
- **Data Room Metadata**: All metadata of a data room is stored in a so-called Data Room Metadata file.
- **File Secret**: Secret from which the client derives the file key and the random storage file name.
- **Data Room members**: Members who can access all data in a data room. More precisely: the entries of the `Members` list of the current Data Room Metadata, each consisting of an [age](https://github.com/FiloSottile/age) recipient and a sign key.
- **Sign Key**: Personal signature key pair of a user (e.g. SSH key pair) used to sign every new version of the Data Room Metadata.
- **Head**: Entry in OpenBao pointing to the currently valid version of the Data Room Metadata. Its version number `metadata.version`, assigned by OpenBao and only ever increasing, is the counter that determines the current version (see [Why OpenBao?](#why-openbao-rollback-protection)).
- **Epoch**: Period during which the membership (`Members`) and the HTTP-Sig key of a data room do not change (see [Epochs](#epochs)).

### Trust Model

The security goals are distributed across different components. For confidentiality and integrity, the API server and storage do **not** have to be trusted; for access control and availability, they do.

| Security goal | Ensured by | Trust in API server / storage required? |
|---|---|---|
| Confidentiality of metadata and files | age and file secrets (client-side) | No |
| Integrity of the Data Room Metadata | Signature with a member's sign key (verified client-side) | No |
| Freshness of the Data Room Metadata (no rollback) | Head in OpenBao (written by the API server with check-and-set, verified by the clients) | No |
| Access control: only members may modify the Data Room Metadata | Shared HTTP-Sig key, **verified by the API server** | Yes |
| Access control at the storage: upload, download, delete | Shared HTTP-Sig key, public key obtained **from the API server** | Yes |
| Availability: data is not deleted or withheld | API server and storage | Yes (cannot be solved otherwise) |

A malicious API server or storage can therefore delete or withhold data, or grant third parties access to the **encrypted** data. However, it can neither read the contents nor manipulate them unnoticed or substitute an outdated version.

Trust assumptions:
- **Clients**: confidentiality and integrity; members trust each other.
- **OpenBao**: freshness and ordering of versions; must be honest and operated separately from the API server.
- **CA or Transparent Keyserver**: confirms the binding of age recipient and sign key to the user (see [Age Recipients and Sign Keys](#age-recipients-and-sign-keys)).
- **API server and storage**: access control and availability only.
- **Not covered by the base design**: collusion between a removed user and the API server (see [Extension: Epoch Verification by the Clients](#extension-epoch-verification-by-the-clients)).

### Why OpenBao? Rollback Protection

**A signature proves that a version is authentic, but not that it is current.** Every old version of the Data Room Metadata also carries a valid signature of a member. If, for example, the API server delivers the version from *before* user B was removed, a client would accept it, and the next upload would again be encrypted for B. The removal would be undone unnoticed (**rollback**).

Detecting a rollback requires a **counter** with the following properties:

| Requirement | Implementation with OpenBao |
|---|---|
| Only increases, cannot be reset | `metadata.version` of the head is assigned by OpenBao itself and incremented by 1 on every write. Deleting, destroying and changing settings are forbidden by policy. |
| Not controlled by the API server | OpenBao is operated **separately** from the API server. The API server may only append new versions via `cas`, but may not modify or delete old ones. |
| Updated atomically | Check-and-set (`cas`) |
| Directly readable by clients | Clients read the head directly from OpenBao, not via the API server. |

**Linking counter and signature:** Each version contains its version number `Version` **signed** in the Data Room Metadata. The client accepts a version only if `Version == metadata.version` of the head. If the API server sets the head to an old version, `Version(old) < metadata.version`, because OpenBao kept counting on the write. If it delivers an old version on download, `H(EncryptedMeta)` does not match the head. Counter (OpenBao) and signature (member) thus check each other; neither side can reset the state unnoticed on its own.

```mermaid
sequenceDiagram
    participant A as API Server
    participant B as OpenBao
    participant C as Client
    Note over B: Head: MetaHash v11, metadata.version 11
    A->>B: write head MetaHash v10, cas = 11
    Note over B: Head: MetaHash v10, metadata.version 12
    C->>A: GET meta
    A-->>C: EncryptedMeta v10
    C->>B: read head
    B-->>C: MetaHash v10, metadata.version 12
    C->>C: signed version 10 != 12 - rollback detected
```

In addition, clients store the last seen version locally, and the API server keeps a control copy of the head (see [Determining the Current Version](#determining-the-current-version)). Both also protect against OpenBao administrators who reset the counter by deleting and recreating the entry.

**Why not an alternative?**
- **API server database:** The API server is precisely the potential attacker.
- **Local client state only:** New devices and new members have no starting point; moreover, the API server could show different states to different clients.
- **Timestamping service:** An old version is also correctly timestamped; a timestamp does not prove that no newer version exists.
- **Transparency log with witnesses:** Possible and stronger (distributed trust), but considerably more complex. OpenBao is existing, widely used software with built-in `cas`.

### Membership Model

The membership of a data room is maintained **exclusively** in the `Members` list of the Data Room Metadata. Each entry contains the age recipient and the sign key of a member, as well as a proof (`KeyProof`) that both keys belong to this identity (see [Age Recipients and Sign Keys](#age-recipients-and-sign-keys)). Only members can decrypt the metadata and thereby access the file keys, and only they can sign valid new versions. No additional maintenance of groups or policies per data room in OpenBao is required.

When a user is added to a data room, they are added to the `Members` list; the file is then re-encrypted for the updated recipient list.

When a user is removed from a single data room, they are removed from the `Members` list, the HTTP-Sig key is rotated and the Data Room Metadata is re-encrypted. Files already downloaded or file keys already known cannot be made inaccessible retroactively.

### Client

Since the API server and the storage are not trusted, most of the logic and in particular all cryptography resides in the client: encryption and decryption, signing and verifying the Data Room Metadata, and verification against the head in OpenBao. Each user has their own [age](https://github.com/FiloSottile/age) key pair and their own sign key pair. For access control at the API server and storage, the client uses the shared HTTP-Sig key from the Data Room Metadata ([HTTP Message Signatures](https://datatracker.ietf.org/doc/html/rfc9421)).

### Cryptography

#### Primitives
- **KDF**: HKDF or [cSHAKE](https://www.nist.gov/publications/sha-3-derived-functions-cshake-kmac-tuplehash-and-parallelhash)
- **Encryption**: [age](https://github.com/FiloSottile/age) and age plugins
- **Signatures of the Data Room Metadata**: personal sign keys of the users as SSH keys with [SSH signatures](https://man.openbsd.org/ssh-keygen#Y) (`ssh-keygen -Y sign -n ge2e-dataroom-meta`). **Hybrid post-quantum SSH keys (ML-DSA combined with Ed25519)**, available from OpenSSH 10.6, are recommended (check the exact key type and version in the OpenSSH version used). Alternatively Ed25519, also hardware-bound as `sk-ssh-ed25519` on FIDO2 tokens (not post-quantum secure).
- **Signature Algorithms for HTTP Message Signatures**: as specified in [RFC 9421](https://datatracker.ietf.org/doc/html/rfc9421); recommended are the post-quantum algorithms from [C2SP httpsig-pq](https://github.com/C2SP/C2SP/blob/main/httpsig-pq.md) (exact algorithm identifiers as defined there)

#### Metadata Encryption

The following information is stored in the Data Room Metadata file:

- The DataroomID and the Version of the Data Room Metadata file
- The hash of the previous version (`PrevHash`) and the epoch information
- The actual file names of the files stored in the Data Room
- The file secret, which is used to derive via KDF the file key used to encrypt the file and the filename under which the file is stored in the storage system
- All members, each with age recipient (public age key), public sign key and `KeyProof`
- The private and public key for [HTTP Message Signatures](https://datatracker.ietf.org/doc/html/rfc9421)

**Data Room Metadata structure:**

```json
{
    "DataroomID": "<DATAROOM_ID>",
    "Version": "<VERSION, == metadata.version of the head in OpenBao>",
    "PrevHash": "<METAHASH_OF_PREVIOUS_VERSION>",
    "Epoch": "<EPOCH, == metadata.version of the epoch entry in OpenBao>",
    "EpochStartHash": "<METAHASH of the version that started this epoch; empty if this version starts the epoch>",
    "PrevEpochStartHash": "<only at epoch start: EpochStartHash of the previous epoch>",
    "Keys": {
        "<FILE_NAME_1>": "<FILE_SECRET_1>",
        "<FILE_NAME_2>": "<FILE_SECRET_2>",
        ...
    },
    "Members": [
        {
            "Name": "<NAME_OR_EMAIL>",
            "AgeRecipient": "<AGE_RECIPIENT>",
            "SignKey": "<PUBLIC_SIGN_KEY>",
            "KeyProof": "<Variant A: MemberCert of the CA | Variant B: reference/hash of the keyserver entry>"
        },
        ...
    ],
    "PrivKeyHttpSig": "<PRIVATE_KEY_HTTP_MESSAGE_SIGNATURE>",
    "PubKeyHttpSig": "<PUBLIC_KEY_HTTP_MESSAGE_SIGNATURE>"
}
```

**Sign, then encrypt:** Each new version is signed by the creating user with their sign key and then encrypted for all age recipients in `Members`:

```
SignedMeta    = { "Meta": <DataroomMeta>, "Signer": "<PUBLIC_SIGN_KEY>", "Signature": Sign(SignKey, "ge2e-dataroom-meta", Meta) }
EncryptedMeta = age_encrypt(Members[].AgeRecipient, SignedMeta)
MetaHash      = H(EncryptedMeta)
```

Since `Meta` contains the `DataroomID`, the `Version` and the `PrevHash`, a signature cannot be moved between data rooms or versions. Without a member's sign key, the API server cannot create a valid version. Since the signature lies inside the encryption, the API server cannot see which member created a version.

All members who can decrypt the Data Room Metadata have access to all files in the Data Room.

#### File Encryption

All files are encrypted and stored with a random name in an untrusted storage (e.g., an S3 bucket). The random file name and the file key are derived using a KDF from the File Secret. Files are encrypted with an authenticated streaming/chunked encryption scheme that allows encrypting and decrypting large files in chunks, for example:
- the [age](https://github.com/FiloSottile/age) plugin [age-plugin-xchacha20poly1305](https://github.com/stsch9/age-plugin-xchacha20poly1305), which uses age's STREAM payload encryption with a symmetric key, or
- [C2SP chunked-encryption](https://github.com/C2SP/C2SP/blob/main/chunked-encryption.md).

#### Key Distribution

Every user who can download the Data Room Metadata file and is contained in its `Members` can decrypt this file and thus has access to all file keys; with the private key for [HTTP Message Signatures](https://datatracker.ietf.org/doc/html/rfc9421) they can also download and decrypt the desired files from the storage. That is, [HTTP Message Signatures](https://datatracker.ietf.org/doc/html/rfc9421) are also used for authentication at the storage. To grant a user access to a data room, they merely need to be added to the `Members` list of the Data Room Metadata file, and the file must be re-encrypted with the additional recipient. Key distribution for a user is therefore very efficient.

#### Key Rotation

If a user is to lose access to a data room, or a key rotation is required for another reason, the Data Room Metadata file is re-encrypted, the private key for [HTTP Message Signatures](https://datatracker.ietf.org/doc/html/rfc9421) is replaced and, if applicable, the `Members` list is adjusted. The API request to modify the Data Room Metadata file is authenticated with the old private key (the user thereby proves to the API that they can decrypt the Data Room Metadata and thus have access to the old private key). Each key rotation starts a new [epoch](#epochs).

For existing files, the file key is not replaced. That is: whoever already has keys or encrypted files can still decrypt stored copies. The protection therefore applies only to future files. Removed users can no longer authenticate at the API server and the storage via [HTTP Message Signatures](https://datatracker.ietf.org/doc/html/rfc9421) after the private key has been replaced, but they might still know file keys of old files. This is no longer the case for new files.
As with key distribution, key rotation is very efficient.

**Race before removal:** Until the key rotation, the user being removed knows the old HTTP-Sig key and is still in `Members`. They could therefore publish a valid version themselves beforehand (including a key rotation). This is covered by the trust assumption "members trust each other". The removal should therefore happen in **one** commit (remove the user from `Members` and rotate the HTTP-Sig key).

#### Age Recipients and Sign Keys

Each user has a post-quantum age key pair (confidentiality) and a sign key pair (integrity). A forged age recipient allows eavesdropping, a forged sign key allows creating valid versions. Both are equally critical. Therefore **both keys are bound jointly to the identity using the same mechanism**; a weaker proof for one of the two keys would determine the overall security. **One** of the following variants must be chosen:

**Variant A: CA signs both keys**
- An internal CA issues a certificate per user `MemberCert = Sign_CA({Identity, AgeRecipient, SignKey, Validity})`. Suitable are e.g. X.509 certificates containing both keys or a custom signed format. SSH certificates can only contain the age recipient via an extension.
- `MemberCert` is stored as `KeyProof` in `Members`.
- Advantage: simple, offline verification, revocation possible.
- Disadvantage: a compromised CA can issue false keys unnoticed.

**Variant B: Transparent keyserver for both keys**
- A [transparent keyserver](https://words.filippo.io/keyserver-tlog/) maintains an entry `{AgeRecipient, SignKey}` per identity; every change is recorded in a public, append-only log.
- A reference or hash of the keyserver entry is stored as `KeyProof` in `Members`.
- Advantage: replacing a key is visible to everyone, including the affected user; no single all-powerful party.
- Disadvantage: more infrastructure, verification requires the keyserver.

For a PoC within an organization, variant A is suitable; variant B if the CA is not to be fully trusted.

Clients verify `KeyProof` when adding a member and when verifying a signature. The proof only confirms the binding **keys ↔ user**, not membership in a specific data room; membership results exclusively from `Members`.

#### Rescue Key
To prevent data loss, the Data Room Metadata files can additionally be encrypted with a rescue age key, or an age plugin such as [age-plugin-vault](https://github.com/stsch9/age-plugin-vault) or [age-plugin-sss](https://github.com/olastor/age-plugin-sss) can be used.

It would also make sense to encrypt the individual files not only with [age-plugin-xchacha20poly1305](https://github.com/stsch9/age-plugin-xchacha20poly1305), but also with a rescue key as described above. This would also prevent the loss of the files if the Data Room Metadata files are lost.

#### Post Quantum

| Component | Post-quantum solution | Protects |
|---|---|---|
| Encryption of metadata and files | post-quantum age recipients and symmetric encryption | Confidentiality |
| Sign keys of the users | hybrid SSH keys (ML-DSA + Ed25519, from OpenSSH 10.6) | Integrity |
| HTTP Message Signatures | post-quantum algorithms according to [C2SP httpsig-pq](https://github.com/C2SP/C2SP/blob/main/httpsig-pq.md) | Access control at API server and storage |

If all three are used, the design is post-quantum secure. Signatures are not affected by the "store now, decrypt later" problem; with classic signatures, however, a future attacker with a quantum computer could compute the private key from a public key:
- **Classic sign keys** (e.g. Ed25519 or FIDO2 `sk-ssh-ed25519`): signing valid versions (integrity). The attacker would additionally have to know the sign keys (stored only encrypted in the Data Room Metadata, but possibly obtainable via CA or keyserver) and perform the upload via the API server or collude with it.
- **Classic HTTP Message Signatures**: authentication at the API server and storage (access control and availability).

Hardware-bound FIDO2 keys (`sk-ssh-ed25519`) currently offer no post-quantum variant; here, protection of the private key (hardware) must be weighed against post-quantum security. Support for C2SP httpsig-pq must be checked in the HTTP Message Signatures libraries used by client, API server and reverse proxy.


### API Server

The API server is used to store the encrypted metadata (Data Room Metadata). The server does not receive any information about the metadata except the `DataroomID`. The encrypted files of each data room are stored in a separate storage, e.g. S3 storage.

#### Data Model

The API server stores **per data room**:

| Field | Description |
|---|---|
| `DataroomID` | Random ID of the data room (key). The name of the data room is not known to the API server (see [Finding Data Rooms](#finding-data-rooms)). |
| `CurrentVersion` | Last committed version `n` (must never decrease) |
| `CurrentMetaHash` | `MetaHash` of the last committed version |

The API server stores **per data room and version number** the committed versions (`CommittedVersions`, key `DataroomID` + `Version`, unique):

| Field | Description |
|---|---|
| `Version` | Version number |
| `MetaHash` | `MetaHash` of the version committed for this number |
| `EpochStart` | Flag indicating whether this version starts a new epoch |

The API server stores **per version of the Data Room Metadata** (content, key `DataroomID` + `MetaHash`; multiple entries with the same version number are possible with concurrent uploads):

| Field | Description |
|---|---|
| `EncryptedMeta` | The encrypted (and internally signed) Data Room Metadata file |
| `MetaHash` | Hash of `EncryptedMeta` |
| `Version` | Version number from the upload (uint64); needed for the upload check and for completing an interrupted commit |
| `PubKeyHttpSig` | The public key for [HTTP Message Signatures](https://datatracker.ietf.org/doc/html/rfc9421) valid from this version onward (the new one on key rotation, otherwise the previous one) |
| `CreatedAt` | Timestamp, for garbage collection of orphaned versions |

A version is valid (committed) if `CommittedVersions[Version].MetaHash == MetaHash`; all other stored versions are provisional or orphaned.

In addition, the API server keeps **short-lived** the already used `nonce` values of HTTP Message Signatures within the `created`/`expires` time window (replay protection).

**Deliberately not** stored on the API server:
- the name of the data room: stored in OpenBao (see [Finding Data Rooms](#finding-data-rooms));
- file names, file secrets, members, signatures and the private HTTP-Sig key: only encrypted in `EncryptedMeta`.

**Garbage collection:** Orphaned versions (not entered in `CommittedVersions`) older than a time window are deleted. Older committed versions may optionally be retained for recovery purposes or also deleted, except for the current version (`CurrentMetaHash`) and the start versions of the epochs (`EpochStart`), which are **never** deleted (see [Epochs](#epochs)).

**PoC implementation:** The data is stored in an embedded key-value database ([bbolt](https://github.com/etcd-io/bbolt)). The database file is configured via `API.DBPath` (e.g. `filemeta.db`), the entries are stored in the bbolt bucket `API.MetaBucket` (default: `filemeta`). A bbolt bucket is a collection of keys within the database file and has nothing to do with an S3 bucket. For large Data Room Metadata files, `EncryptedMeta` can alternatively be stored in the storage and referenced in the database only via `MetaHash`.

**Endpoints (excerpt):**
- `PUT /meta/<DataroomID>/<MetaHash>`: upload a new version (does not overwrite an existing version), see [Upload Authorization](#upload-authorization)
- `GET /meta/<DataroomID>`: download the current version, see [Download](#download)
- `GET /meta/<DataroomID>/<MetaHash>`: download a specific version
- `GET /pubkey/<DataroomID>`: `PubKeyHttpSig` of the current version (for the reverse proxy), see [Public Key for the Storage](#public-key-for-the-storage)

#### Determining the Current Version

Which version is current and which versions start an epoch is recorded twice:
- **OpenBao (authoritative):** head and epoch entry. The API server writes them via `cas`, the clients read them directly from OpenBao (see [Why OpenBao?](#why-openbao-rollback-protection)).
- **API server (control copy):** `CurrentVersion`, `CurrentMetaHash` and `CommittedVersions` incl. `EpochStart` (see [Data Model](#data-model)).

Before every upload, download and every release of a public key (`GET /pubkey`), the API server reconciles both:

1. Read head `{MetaHash}` together with `metadata.version` from OpenBao.
2. Check: `metadata.version == CurrentVersion` and `MetaHash == CurrentMetaHash`.

Only then is `n = CurrentVersion` considered the current version, and its `EncryptedMeta` or `PubKeyHttpSig` is used. A new public key thus automatically becomes valid with the commit of its version; a separate switch-over is not necessary.

| Result | Meaning | Reaction |
|---|---|---|
| Check successful | Normal case | Use version `n` |
| `metadata.version == CurrentVersion + 1` and the head points to a stored version with `Version == CurrentVersion + 1` | Crash between commit of the head and update of `CommittedVersions`/`CurrentVersion` | Complete the update (see [Commit by the API Server](#commit-by-the-api-server)) and use the version |
| Any other deviation, or head points to an unknown `MetaHash` | Head reset, manipulated or inconsistent | Reject all requests for the data room, raise an alarm (availability only) |

**Why reconcile with its own records?** An OpenBao administrator could bypass the policies, delete the head entry including metadata, let the counter start over and write the head often enough until `metadata.version` equals an old version `k` and the head points to `MetaHash(k)`. Without its own records, the API server would then use the old `PubKeyHttpSig(k)`, which a removed user still knows. Reconciliation detects this, since `CurrentVersion > k` and `CurrentMetaHash != MetaHash(k)`. Clients protect themselves analogously by storing the last seen version locally and rejecting smaller versions. Neither side (OpenBao or API server) can thus reset the state unnoticed on its own.

**Caching:** The API server may cache the head briefly (a few seconds). If the verification of an HTTP Message Signature fails, it re-reads the head before rejecting.

#### Upload Authorization

| Case | Proofs in the request |
|---|---|
| **New data room** (version 1) | No HTTP Message Signature possible (no public key stored yet). Neither a data room on the API server nor a head in OpenBao may exist for the `DataroomID`. Optional: proof of an OpenBao identity (e.g. identity token). |
| **New version** (file upload, file deletion, change group members incl. key rotation) | HTTP Message Signature with the key of the current version `n` (i.e. with the old key on key rotation). |

In both cases, the request contains `EncryptedMeta`, the new `Version` in plaintext, the `PubKeyHttpSig` valid from this version onward (the new one on key rotation, otherwise the previous one) and, if applicable, the flag "new epoch".

The API server checks in this order:
1. Only for an existing data room: determine the current version `n` (see [Determining the Current Version](#determining-the-current-version)); reject on deviation.
2. Only for an existing data room: verify the HTTP Message Signature with `PubKeyHttpSig(n)`. It covers at least `@method`, `@target-uri`, `content-digest`, `created`, `expires` and `nonce` (protection against manipulation and replay).
3. `Version == n + 1` (for a new data room: 1).
4. `MetaHash` in the request path == hash of the uploaded file.

**Why does the client send the version?** The API server cannot read the encrypted file. The plaintext version tells it which version the change is based on, and thus protects against lost updates: if another client has meanwhile committed `n+1`, check 3 fails. If the API server assigned the number itself, the intermediate change would be lost. The API server cannot verify whether the plaintext version and the signed version match; on mismatch, the clients reject the version when reading (availability only).

#### Commit by the API Server

Only the API server may write the head and epoch in OpenBao. After successful [authorization](#upload-authorization):

1. Store the version **provisionally**: create an entry under `(DataroomID, MetaHash)`, **without** an entry in `CommittedVersions`.
2. Set the head in OpenBao to `{MetaHash}` with `options.cas = n`; OpenBao sets `metadata.version = n+1`.
3. In **one transaction** and only if `CurrentVersion` is still `n`: `CommittedVersions[n+1] = {MetaHash, EpochStart}`, `CurrentVersion = n+1`, `CurrentMetaHash = MetaHash`. `CurrentVersion` must never decrease.
4. If flagged "new epoch": update the epoch entry with `options.cas = e` (see [Epochs](#epochs)).
5. Report success to the client. If `cas` fails, the API server reports a conflict (e.g. HTTP `409 Conflict`); the client reloads and retries.

This order ensures that the head never points to a non-existent version. A crash before step 2 only leaves an orphaned version; a crash between step 2 and 3 is detected at the next reconciliation and step 3 is completed. Since the commit is atomic via `cas` in OpenBao and the update is conditional, it also works with multiple API server instances.

**Concurrent uploads:** Since `CommittedVersions` contains only **one** hash per data room and version number (see [Data Model](#data-model)), it is unambiguous which version was accepted even for concurrent uploads with the same number, even if the orphaned version has not (yet) been deleted and further versions have followed.

The client does not blindly trust the success message, but **verifies the head in OpenBao after the commit** (`MetaHash` of its own version and `metadata.version == n+1`). On error or timeout, it also checks the head first before retrying the upload.

Whether the API server performs these checks correctly only affects access control and availability, not integrity: the clients verify the signature, the head and their locally stored version themselves.

#### Consistency for Concurrent Changes

Lost updates are prevented **without a lock**: the client specifies the version `n+1` on which its change is based ([Upload Authorization](#upload-authorization), check 3), and the API server sets the head via `options.cas = n` ([Commit by the API Server](#commit-by-the-api-server)). If two clients upload a version `n+1` at the same time, the first commit wins; the second receives `409 Conflict`, reloads, re-applies its change and retries with random backoff. The losing version remains orphaned (see [Data Model](#data-model)).

`cas` is a **built-in feature of OpenBao's KV v2 secrets engine**:
- OpenBao maintains a gapless, increasing version number `metadata.version` for each KV entry, which is incremented by 1 on every successful write and returned on read.
- When writing with `options.cas = n`, OpenBao atomically checks whether the entry is still at state `n` and rejects otherwise ("check-and-set parameter did not match the current version"). `cas = 0` only writes if the entry does not yet exist.
- `cas_required=true` enforces `cas` on every write (see [Building Blocks](#building-blocks)).
- OpenBao only checks the number, **not the content**; hash, signature and version are verified by the clients.

Advantages over a lock: crashed clients do not block the data room, locks cannot be held indefinitely by abuse, and OpenBao decides the order atomically.

#### Public Key for the Storage

The storage reverse proxy (see below) also uses the same public key for [HTTP Message Signatures](https://datatracker.ietf.org/doc/html/rfc9421) authentication by retrieving the public key via an HTTP request. That is, the API server provides an endpoint (`GET /pubkey/<DataroomID>`) that returns the `PubKeyHttpSig` of the current version (see [Determining the Current Version](#determining-the-current-version)).

#### Download

The client downloads the current Data Room Metadata via `GET /meta/<DataroomID>` **without specifying the hash**. The API server reads the head `{MetaHash}` together with `metadata.version` from OpenBao and reconciles it with `CurrentVersion` and `CurrentMetaHash` (see [Determining the Current Version](#determining-the-current-version)). It then returns `EncryptedMeta` of this version together with the version number. Since the API server thus determines which version is delivered, **the client must still read the head itself from OpenBao** and compare it with `H(EncryptedMeta)` and the `Version` in the signed Data Room Metadata (see [Flow](#flow)); only then is a rollback by the API server detected.

Specific versions can still be loaded via `GET /meta/<DataroomID>/<MetaHash>` (e.g. for [epoch verification](#extension-epoch-verification-by-the-clients)).

Downloading the Data Room Metadata requires **no additional authentication**. Authentication via [HTTP Message Signatures](https://datatracker.ietf.org/doc/html/rfc9421) is not possible here, since the private key is only known after decrypting the Data Room Metadata. Further authentication (e.g. mTLS) is not necessary:

- **The DataroomID acts as a capability:** It is generated randomly with at least 128 bits of entropy from a cryptographically secure random number generator (recommended: 256 bits, e.g. Base64url-encoded). It therefore cannot be guessed. Due to the birthday paradox, a random collision of two IDs is only to be expected at about 2^64 data rooms with 128 bits. Nevertheless, the API server rejects an already existing ID on creation.
- **Confidentiality does not depend on download protection:** Even someone who knows the DataroomID can only decrypt the Data Room Metadata if they are in the `Members` list.

However, whoever knows the DataroomID can download the encrypted Data Room Metadata and derive metadata from it: size, number of age stanzas (group size) as well as number and times of versions. The DataroomID is known to:
- current and **former** members,
- OpenBao (path names),
- the API server, the reverse proxy and possibly their logs, since the ID is part of the URL.

The DataroomID should therefore not appear in publicly accessible logs. It is to be treated as confidential, but it is not a secret in the cryptographic sense. If this metadata leak is also to be prevented, the download can optionally be bound to an OpenBao identity, e.g. via an identity token issued by OpenBao.

### Integrity and Freshness of the Data Room Metadata

**Forgery** is prevented by the members' signatures (see [Metadata Encryption](#metadata-encryption)); **rollback** and different versions for different clients are prevented by the head in an [OpenBao](https://openbao.org) (open-source fork of HashiCorp Vault) or HashiCorp Vault instance operated independently of the API server (see [Why OpenBao? Rollback Protection](#why-openbao-rollback-protection)). OpenBao is used only as a KV store with check-and-set; a Transit engine and groups or policies per data room are not necessary.

#### Building Blocks

- **Head entry per data room** in KV v2 (`kv/datarooms/<DataroomID>/head`): contains `{MetaHash}` of the currently valid version. The version number is the `metadata.version` of the entry. Written only by the API server with `cas` (see [Commit by the API Server](#commit-by-the-api-server)).
- **Epoch entry per data room** in KV v2 (`kv/datarooms/<DataroomID>/epoch`): each version of this entry corresponds to an epoch and contains `{MetaHash}` of the Data Room Metadata version that started the epoch. The epoch number is the `metadata.version` of the entry. Written only by the API server with `cas` (see [Epochs](#epochs)).
- **Invitations per user** in KV v2 (`kv/users/<User>/datarooms/<DataroomID>`): contains `{Name, InvitedBy}` (see [Finding Data Rooms](#finding-data-rooms)).

Note: `kv/data/...`, `kv/metadata/...`, `kv/delete/...` and `kv/destroy/...` are **not separate storage locations**, but different API paths to the **same** entry: `data` reads/writes the content (incl. `metadata.version` in the response, older versions via `?version=k`), `metadata` manages versions and settings (`cas_required`, `max_versions`), `delete` and `destroy` are actions for (soft) deleting or destroying versions.

**KV engine configuration** (once by an admin, `kv/config`):
- `cas_required=true`: every write must specify `cas`.
- `delete_version_after=0`: no automatic deletion of old versions.
- `max_versions` sufficiently high so that all epochs are retained. Caution: `max_versions=0` does not mean "unlimited", but the default of 10. Optionally, heads and epochs can be stored in separate KV mounts with different `max_versions`, since the history of the head is not needed.

**Policy for all users of the organization** (`dataroom-user`, assigned via a single organization-wide group):

```hcl
# Read-only access to head and epochs of all data rooms (knowledge of the DataroomID required)
path "kv/data/datarooms/+/head"  { capabilities = ["read"] }
path "kv/data/datarooms/+/epoch" { capabilities = ["read"] }

# No deleting, no destroying, no changing settings, no listing
path "kv/delete/datarooms/*"   { capabilities = ["deny"] }
path "kv/destroy/datarooms/*"  { capabilities = ["deny"] }
path "kv/metadata/datarooms/*" { capabilities = ["deny"] }

# Read, list and delete own invitations
path "kv/data/users/{{identity.entity.name}}/datarooms/*"     { capabilities = ["read"] }
path "kv/metadata/users/{{identity.entity.name}}/datarooms/*" { capabilities = ["list", "read", "delete"] }

# Invite other users: only create new entries, do not overwrite
path "kv/data/users/+/datarooms/+" { capabilities = ["create"] }
```

Users have **read-only access** to head and epoch. A removed user therefore cannot modify the head.

**Policy for the API server** (`dataroom-api`):

```hcl
# Create, read and update head and epochs (only with cas, see cas_required)
path "kv/data/datarooms/+/head"  { capabilities = ["create", "read", "update"] }
path "kv/data/datarooms/+/epoch" { capabilities = ["create", "read", "update"] }

# No deleting, no destroying, no changing settings
path "kv/delete/datarooms/*"   { capabilities = ["deny"] }
path "kv/destroy/datarooms/*"  { capabilities = ["deny"] }
path "kv/metadata/datarooms/*" { capabilities = ["deny"] }
```

The API server authenticates with its own machine identity (e.g. AppRole or Kubernetes Auth). It too can neither modify nor delete old versions of head and epoch; it can only append new versions.

#### Finding Data Rooms

The user only knows the name of a data room, while the API server only knows the `DataroomID`. The mapping name → ID is stored as an invitation in OpenBao:

1. **Invite:** Whoever adds a user to a data room creates the entry `kv/users/<User>/datarooms/<DataroomID>` with `{Name, InvitedBy}` in OpenBao (`cas = 0`, create only, do not overwrite).
2. **Login** to OpenBao (e.g. OIDC).
3. **Determine own data rooms:** `LIST kv/metadata/users/<self>/datarooms/` returns the IDs, the entries return the names.
4. The client shows the list of names; after selection, it continues with the corresponding `DataroomID`.

Properties:
- Works on any device, without a locally stored mapping and without first decrypting a Data Room Metadata file.
- A user's invitations can only be read by that user.
- If a user is removed from a data room, their invitation remains. The client detects the removal because it can no longer decrypt the current Data Room Metadata, and deletes the entry.
- The name is not visible to the API server and the storage, but it is visible to OpenBao administrators.

#### Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant B as OpenBao
    participant A as API Server
    C->>B: Login e.g. OIDC
    C->>A: GET meta DataroomID
    A->>B: read kv head DataroomID
    B-->>A: MetaHash, metadata.version n
    A->>A: check head == CurrentVersion n and CurrentMetaHash
    A-->>C: EncryptedMeta + Version n
    C->>B: read kv head DataroomID
    B-->>C: MetaHash, metadata.version n
    C->>C: compare hash with head, decrypt, verify signature and version
    Note over C: change produces version n+1
    C->>C: sign meta with own sign key, encrypt
    C->>A: PUT meta DataroomID MetaHash + Version n+1 + PubKeyHttpSig, HTTP-Sig with key of version n
    A->>B: read kv head DataroomID
    A->>A: check head == CurrentVersion n and CurrentMetaHash
    A->>A: verify HTTP-Sig with PubKeyHttpSig of version n, hash and version, store provisionally
    A->>B: write kv head MetaHash with cas = n
    A->>A: set CommittedVersions n+1, CurrentVersion and CurrentMetaHash
    opt New epoch
        A->>B: write kv epoch MetaHash with cas = e
    end
    A-->>C: Success
    C->>B: read kv head DataroomID
    B-->>C: MetaHash, metadata.version n+1
    C->>C: verify own MetaHash and version n+1
    Note over A: From now on PubKeyHttpSig of version n+1 applies
```

**Reading (e.g. file download, list files):**
1. Load `EncryptedMeta` from the API server via `GET /meta/<DataroomID>`. The version supplied by the API server is only a hint; the following checks are authoritative.
2. Read the head `{MetaHash}` together with `metadata.version` **directly from OpenBao**, never via the API server.
3. Check that `H(EncryptedMeta) == MetaHash`. On mismatch, retry from step 1 (a new version may have been committed in the meantime); on repeated mismatch, abort (manipulation or rollback).
4. Decrypt and verify:
   - the signature is valid with `Signer`,
   - `Signer` is the sign key of an entry in `Members` of this version, and its `KeyProof` is valid,
   - `DataroomID` matches and `Version == metadata.version` of the head (otherwise rollback),
   - `Epoch` is not smaller than the `metadata.version` of the epoch entry in OpenBao,
   - `Version` is not smaller than the last locally seen version (protection against a reset of the counter in OpenBao, e.g. by an OpenBao administrator),
   - if `Version` is exactly 1 greater than the last locally seen version, `PrevHash` must equal its `MetaHash` (for larger jumps, `PrevHash` is not verified in the base design, see [Extension](#extension-epoch-verification-by-the-clients)).
5. Store `Version` and `MetaHash` locally as the last seen state.
6. Optional: show the user changes in the `Members` list compared to the last locally known version.

**Writing (e.g. file upload, file deletion, change group members):**
1. Load and verify the Data Room Metadata as above (version `n`).
2. Create new version `n+1` with `PrevHash = MetaHash(n)`, sign it with the own sign key and encrypt it for all age recipients in `Members`.
3. Upload `EncryptedMeta`, `Version = n+1`, the `PubKeyHttpSig` valid from the new version onward and, if applicable, the flag "new epoch" to the API server via `PUT /meta/<DataroomID>/<MetaHash>` (authenticated via HTTP Message Signature with the key of the current version `n`).
4. The API server performs the **commit** (see [Commit by the API Server](#commit-by-the-api-server)). On conflict: reload, re-apply the change and repeat from step 2.
5. **Verification:** read the head directly from OpenBao and check that it points to the own `MetaHash` and `metadata.version == n+1`. On error or timeout in step 4, also perform this check first before retrying the upload.

The order in the API server (first store provisionally, then the head) ensures that the head never points to a non-existent version.

#### Epochs

An **epoch** is a period during which `Members` and the HTTP-Sig key do not change. A new epoch only starts when members are added or removed or on a key rotation. Normal changes (file upload, file deletion) remain in the same epoch. Since membership changes are rare, there are considerably fewer epochs than versions.

- **Data Room Metadata:** Each version contains `Epoch` and `EpochStartHash` (MetaHash of the version that started the epoch). The version that starts an epoch contains `PrevEpochStartHash` instead.
- **OpenBao:** Each epoch is stored with number and hash in the epoch entry `kv/datarooms/<DataroomID>/epoch`: version `e` of this entry contains `{MetaHash}` of the start version of epoch `e` (`Epoch == metadata.version`). It is written **exclusively by the API server** with `cas`:
  - when creating the data room with `cas = 0` (epoch 1),
  - at the start of a new epoch with `cas = e` (epoch `e+1`), **after** the successful commit of the head. The client flags in the upload that the version starts a new epoch.
- **Repair:** If writing the epoch entry fails after the commit of the head (e.g. API server crash), the API server adds the missing epoch at the next upload: it records the flag "new epoch" for each version and compares the number of epoch start versions with the `metadata.version` of the epoch entry. An upload that starts a new epoch is only accepted once the epoch entry is up to date.
- **Client verification (base design):** The client only checks that `Epoch` of the current version is not smaller than the `metadata.version` of the epoch entry.
- **Immutability:** Old epochs must not be modified or removed retroactively. KV v2 creates a new version on every write; existing versions cannot be modified. Deleting, destroying and changing settings are forbidden by policy, automatic deletion is disabled (see [Building Blocks](#building-blocks)).
- **API server:** The start versions of all epochs remain stored on the API server (no garbage collection).

In the base design, the epochs are **maintained by the API server, but not fully verified by the clients**. Verification of the epoch chain is only necessary to protect against collusion between a removed user and the API server and is described in [Extension: Epoch Verification by the Clients](#extension-epoch-verification-by-the-clients).

#### Properties and Limitations

| Attack | Result |
|---|---|
| API server forges Data Room Metadata | Prevented: no valid signature without a member's sign key |
| API server delivers an older version (rollback) | Detected: mismatch with the head or `Version != metadata.version` |
| Different versions for different clients | Prevented, as long as OpenBao is honest |
| API server reports success but does not commit | Detected: client verifies the head in OpenBao after the commit |
| API server sets the head to an old or forged version | Detected (hash, signature, `Version != metadata.version`); availability only |
| API server refuses commits | Not prevented; availability only |
| Concurrent changes | Prevented by check-and-set |
| Removed user (after key rotation) uploads a new version | Prevented: does not know the new HTTP-Sig key |
| Removed user or other user of the organization resets the head | Prevented: users have read-only access to head and epoch |
| User being removed publishes their own version before removal | Not prevented; covered by the trust assumption (see [Key Rotation](#key-rotation)) |
| Removed user colludes with the API server | **Not** prevented in the base design (see [Extension](#extension-epoch-verification-by-the-clients)) |
| OpenBao administrator resets the counter (deleting and recreating the head) | Detected by the API server (`CurrentVersion`, `CurrentMetaHash`) and by clients with a locally stored version |
| OpenBao administrator and API server collude | Only detected by clients with a locally stored version; **new devices and new members are not protected** |

For further risks and trust assumptions see [Security Considerations](#security-considerations), in particular [OpenBao as Trust Anchor](#openbao-as-trust-anchor).

### Storage

All files are encrypted and stored with a random name in an untrusted storage (e.g., an S3 storage). Authentication is handled by a reverse proxy using [HTTP Message Signatures](https://datatracker.ietf.org/doc/html/rfc9421). The reverse proxy forwards upload, download and delete requests to the storage (e.g. S3 storage). The reverse proxy retrieves the public key from the API server via an HTTPS request. The client provides the `DataroomID`, so that the reverse proxy can query the matching public key from the API server via `GET /pubkey/<DataroomID>`.

**Trust assumption:** The reverse proxy trusts the API server when it hands out the public key. A malicious API server could give the reverse proxy its own public key and thereby gain access to the (encrypted) files in the storage or delete files. Confidentiality is not affected, but availability is.


## How it works

The following steps are used in several flows:

- **Find data room**: login to OpenBao, list own invitations and determine the `DataroomID` for the selected name (see [Finding Data Rooms](#finding-data-rooms)).
- **Load and verify**: find data room, load `EncryptedMeta` via `GET /meta/<DataroomID>`, read the head `{MetaHash}` together with `metadata.version` and the epoch entry directly from OpenBao, check `H(EncryptedMeta) == MetaHash` (retry once on mismatch), decrypt, verify the signature (`Signer` must be in `Members`, `KeyProof` valid), check `DataroomID`, `Version == metadata.version` and `Epoch >= metadata.version` of the epoch entry, check `Version` against the last locally seen version (not smaller; at exactly +1 check `PrevHash`) and store the new state locally. Abort on mismatch (manipulation or rollback). For details see [Flow](#flow), Reading.
- **Commit**: create new version `n+1` with `PrevHash`, sign it with the own sign key, encrypt it for all `Members`, upload it together with `Version = n+1` and the `PubKeyHttpSig` valid from `n+1` onward via `PUT /meta/<DataroomID>/<MetaHash>` (authentication via [HTTP Message Signatures](https://datatracker.ietf.org/doc/html/rfc9421) with the key of the current version `n`). The API server sets the head with `options.cas = n` (see [Commit by the API Server](#commit-by-the-api-server)). The client then verifies the head in OpenBao (`MetaHash` and `metadata.version == n+1`). On conflict: start again from "Load and verify".

### Dataroom creation

- Generate random `DataroomID` (at least 128 bits, recommended 256 bits, CSPRNG)
- Check if dataroom already exists via API and OpenBao
- Read members (name, age recipient, sign key, `KeyProof`) from local members file and verify the `KeyProof` of each member
- Generate HTTP Message Signatures keypair (privateKey, publicKey)
- Create `DataroomMeta` with `Version = 1`, `Epoch = 1`, keys, members, privateKey and publicKey
- Sign `DataroomMeta` with the own sign key and encrypt it for all members using streaming encryption
- Upload the encrypted `DataroomMeta` file via the API server with publicKey
- The API server creates head `{MetaHash}` in OpenBao with `options.cas = 0` (only succeeds if the head does not exist yet; afterwards `metadata.version == 1`) and epoch `{MetaHash}` with `options.cas = 0` (epoch 1), and sets `CommittedVersions[1] = {MetaHash, EpochStart = true}`, `CurrentVersion = 1` and `CurrentMetaHash = MetaHash`
- Verify head and epoch in OpenBao
- Create invitations `kv/users/<User>/datarooms/<DataroomID>` with `{Name, InvitedBy}` for all members (including oneself)

### File upload

- Load and verify `DataroomMeta` (version `n`, HTTP-Sig key for the storage)
- Generate random file secret
- Derive filename and filekey from file secret using KDF
- Encrypt and upload file with derived filename into the Storage (authenticated via [HTTP Message Signatures](https://datatracker.ietf.org/doc/html/rfc9421) with the HTTP-Sig key from `DataroomMeta`)
- Update `DataroomMeta` with new file information (filename, file secret)
- Increment `DataroomMeta` version (same epoch)
- Commit
- On conflict: load and verify `DataroomMeta` again and re-apply the change; the uploaded file and its file secret remain valid
- If commit fails permanently: delete the uploaded file from Storage

### File download

- Load and verify `DataroomMeta`
- Verify file exists in `DataroomMeta.Keys`
- Create destination directory
- Derive filename and filekey from file secret using KDF
- Download file from Storage using derived filename
- Decrypt file stream using filekey
- Copy decrypted data to destination file

### File deletion

- Load and verify `DataroomMeta`
- Verify file exists in `DataroomMeta.Keys`
- Remove file entry from `DataroomMeta.Keys`
- Increment `DataroomMeta` version (same epoch)
- Commit
- On conflict: load and verify `DataroomMeta` again and re-apply the change; if the file no longer exists in `DataroomMeta.Keys` (already deleted by another client), stop without committing
- Delete file from Storage using derived filename (only after successful commit)

### List files

- Load and verify `DataroomMeta`
- Print all file entries from `DataroomMeta.Keys`

### List Members

- Load and verify `DataroomMeta`
- Print all members from `DataroomMeta.Members`

### Change group members

- Read new members from local members file and verify the `KeyProof` of new members
- Load and verify `DataroomMeta`
- Generate new keypair for [HTTP Message Signatures](https://datatracker.ietf.org/doc/html/rfc9421)
- Update `DataroomMeta` with new members list, new privateKey and publicKey
- Increment `DataroomMeta` version, set `Epoch = e+1`, `PrevEpochStartHash` = start hash of epoch `e`
- Sign with the own sign key and encrypt updated `DataroomMeta` for the new members
- Upload via the API server, authenticated via [HTTP Message Signatures](https://datatracker.ietf.org/doc/html/rfc9421) with the **old** private key, including `Version = n+1`, the new `PubKeyHttpSig` and the flag "new epoch"
- The API server commits the head with `options.cas = n` and writes the epoch `{MetaHash}` with `options.cas = e` (epoch `e+1`); from now on the API server uses the new public key, since it is the `PubKeyHttpSig` of the version the head points to
- Verify head and epoch in OpenBao
- Create invitations for new members

No action in OpenBao is required for removed members.

## Security Considerations

The basic division of trust assumptions is described in the [Trust Model](#trust-model). The remaining risks and limitations are summarized below.

### Shared HTTP Message Signatures Key

The private HTTP Message Signatures key is shared among all members of a data room and serves exclusively for **access control** at the API server and the storage. Every member appears there as the same data room identity; the API server and the reverse proxy cannot distinguish members. This key is not relevant for the **integrity** of the Data Room Metadata; integrity is ensured by the personal sign keys.

### Accountability

- Every version of the Data Room Metadata is attributable to a member through the signature. This attribution is only visible to members, since the signature is encrypted.
- Writes to invitations are attributable to individual users via the **OpenBao audit log**. Head and epoch are written only by the API server.
- Accesses to the storage (upload, download, delete) are **not** attributable to individual members, since they use the shared HTTP-Sig key.
- Users are not anonymous towards OpenBao.

### Removing Members

- **Effective with the key rotation**: With the commit of the new epoch, the removed user no longer receives new file secrets and can no longer authenticate at the API server and the storage, since they lack the new HTTP-Sig key.
- **Time window until the key rotation**: Until then, the user being removed can still access the storage with the old key, i.e. download or **delete** encrypted files (availability), and publish a version themselves (see [Key Rotation](#key-rotation)). The removal should therefore take place immediately and in one commit.
- **No retroactive protection**: Already known file secrets and downloaded files remain readable for the removed user. Since the storage is considered untrusted, after the key rotation only the access control at the storage protects the old files. If the removed user obtains the encrypted files by other means (e.g. through collusion with the storage operator), they can decrypt all files that existed up to their removal. New files are protected. Optionally, existing files can be gradually re-encrypted with a new file secret.
- **No head manipulation**: A removed user only has read access to head and epoch in OpenBao and therefore cannot modify them.

### Membership Management

Every member can sign new versions and thereby add or remove members. A single member can therefore remove the others and take over the data room. This is covered by the trust assumption "members trust each other". Clients should detect changes to the `Members` list compared to the last known version and show them to the user.

### Sign Keys and CA

- The CA or keyserver confirms the binding **keys ↔ user**, **not** membership in a data room. Removed users also continue to have a valid `KeyProof`.
- A compromised sign key of a member allows creating valid versions, a compromised age key allows eavesdropping. Hardware-bound keys (e.g. FIDO2 `sk-ssh-ed25519`, age-plugin-yubikey) mitigate this risk. A compromised key must be replaced by a new epoch without this key; in addition, the CA can revoke the certificate or the keyserver entry can be replaced.
- **Variant A:** A compromised CA can issue keys for arbitrary identities; this only affects the addition of new members, since existing members are stored in `Members` with their concrete keys. Issuance is not publicly verifiable.
- **Variant B:** A malicious keyserver can only add false keys visibly to the log; users and monitors can detect this.

### OpenBao as Trust Anchor

- OpenBao must be honest and **operated separately from the API server and the storage**. A compromised OpenBao or its administrators can modify the head and the epochs (rollback, different views), but cannot create validly signed versions. A reset of the counter is detected by the API server (reconciliation with `CurrentVersion`/`CurrentMetaHash`, see [Determining the Current Version](#determining-the-current-version)) and by clients with a locally stored version. If an OpenBao administrator and the API server collude, only clients with a locally stored state are protected, but not new devices and new members (see [Properties and Limitations](#properties-and-limitations)).
- The API server has write access to head and epoch, but can only append new versions with it. A reset or a forged version is detected by the clients; refusing commits only affects availability.
- Without a reachable OpenBao, neither changes nor freshness checks are possible. In this case, clients must not use any Data Room Metadata unverified.

### Malicious API Server and Storage

- Can delete or withhold Data Room Metadata and files (availability). Backups or the [rescue key](#rescue-key) mitigate the risk of data loss.
- Can grant third parties access to the encrypted data, e.g. by the API server giving the reverse proxy its own public key (see [Storage](#storage)).
- Can, on their own, neither read the contents nor manipulate them unnoticed or substitute an older version.

### Metadata Leakage

Despite encryption, the following information is visible:
- **API server**: `DataroomID`, number and times of versions, size of the Data Room Metadata and the number of age stanzas (group size).
- **Storage**: number, size and access patterns of the encrypted files.
- **OpenBao**: identity of the users, DataroomIDs, invitations incl. names of the data rooms, number of versions and epochs and times of changes.
- **Network**: IP addresses and access times of the clients.

### Rescue Key

A rescue key is effectively a non-removable member with access to all data of a data room. It must be protected accordingly (e.g. via [age-plugin-vault](https://github.com/stsch9/age-plugin-vault), [age-plugin-sss](https://github.com/olastor/age-plugin-sss) or an HSM).

## Extension: Epoch Verification by the Clients

This section describes an **optional extension** for the case not covered by the base design in which a **removed user B colludes with the API server**.

### Attack

1. User B is removed from the data room in epoch `k`.
2. B creates a new version in which they add themselves back to `Members`, and signs it with their sign key, which still has a valid `KeyProof`.
3. The API server accepts the upload without a valid HTTP Message Signature and sets the head in OpenBao via `cas`.
4. In the base design, the clients only check whether the signer is in `Members` of **this** version. That is the case; the version is accepted.
5. With the next upload by a member, the data is again encrypted for B; the removal of B has been undone unnoticed.

Neither the CA or keyserver (which only confirm identity, not membership) nor the HTTP-Sig key (which is verified by the malicious API server) prevent this attack.

### Predecessor Rule at Epoch Boundaries

- **Normal version:** The signer must be in `Members` of the current epoch.
- **Start of a new epoch `k+1`:** The signer must be in `Members` of the **previous** epoch `k`.

So that B cannot add themselves back without having been a member in the previous epoch, the client verifies the chain of epochs:

1. The client stores the last verified state `{Epoch, EpochStartHash, Members}` locally.
2. After an offline phase, it reads versions `k+1 … m` of the epoch entry from OpenBao (`?version=…`) and thus obtains the hashes of the start versions.
3. It loads only these **start versions** from the API server and verifies them in order: hash, `PrevEpochStartHash` and signer ∈ `Members` of the previous epoch.
4. It then verifies the version the head points to: same epoch, matching `EpochStartHash`, signer ∈ `Members` of the epoch.

Versions within an epoch do not need to be verified. The effort thus depends on the number of membership changes, not on the number of uploads. Prerequisites are the [immutability of the epochs](#epochs) in OpenBao and the retention of the start versions on the API server (if they are missing, the client cannot verify; this only affects availability).

**Optimization:** Instead of the complete Data Room Metadata, a small, separate epoch record (only `Members`, `PubKeyHttpSig`, references and signature) can be stored and verified per epoch.

### Problem 1: Verification without Decryption

In the base design, the signature lies inside the encryption. A client therefore cannot verify an epoch that it cannot decrypt. This enables the following attack: B adds themselves in `k+1`, removes all other members in `k+2` and re-adds them in `k+3`. The members cannot decrypt `k+2` and, if they skipped epochs they cannot decrypt, would only verify from `k+3` onward.

Solution:
- Epoch start versions additionally receive an **outer signature** over a plaintext header (`DataroomID`, `Epoch`, `PrevEpochStartHash`, signer) and the ciphertext (encrypt, then sign).
- The `Members` list does **not** need to be in plaintext for this: to verify epoch `k+1`, the client only needs `Members(k)`, which it already knows.
- An epoch whose outer verification fails is invalid and is ignored with a warning; an honest member continues the chain with a valid epoch.
- A **valid** epoch that the client cannot decrypt means that the user was legitimately removed. The client must not skip it.
- Disadvantage: the API server sees which sign key signed an epoch.

### Problem 2: User Removed and Re-added

If user A is removed in epoch `k+2` and re-added in `k+3`, A cannot decrypt `k+2` and therefore does not know `Members(k+2)`. A thus cannot verify whether the signer of `k+3` was a member in `k+2`. If A accepted `k+3` anyway, the above attack would be possible again.

Possible solutions:
- **New invitation:** Re-admission is treated like the admission of a new member. The inviter transmits a signed starting point `{Epoch, EpochStartHash}` via a separate channel; A only verifies from this starting point onward. Disadvantage: A must trust the inviter.
- **Commitments:** Each plaintext header contains `MembersCommit = H(salt || Members)`. The epoch of re-admission contains, in its encrypted part, the openings `{Members, salt}` of all epochs that A could not decrypt. A can thus verify the gap completely on their own. Disadvantage: A learns who was a member during the gap.

For **new members**, an invitation with a starting point is required in any case, since there is no earlier epoch from which they could verify.


## License

This project is licensed under the Apache License 2.0. See the [LICENSE](LICENSE) file for details.


## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
