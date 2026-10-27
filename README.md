# ge2e-cloud-spec

**WARNING**: This is just a PoC.

## Overview

`ge2e-cloud` is a project for storing data on untrusted storage and sharing it with other people. In addition, none of the metadata is stored in plain text on the server. Client-side encryption is therefore a necessary feature, but not the only one. The secure distribution of the keys is a much greater challenge (see [E2EE Storage Done Right](https://securitycryptographywhatever.com/2025/05/19/e2ee-storage/)). It should be possible to change the group of people who have access to the files at any time. This means 
- When a user is added to the group, that user should be granted access to all files quickly. 
- If a person is removed from the group, a rekey should be performed as efficiently as possible.
- Group members can prove to the server that they have access to all current keys (e.g. file keys), particularly if they wish to re-encrypt the file keys (e.g. if a member is removed from the group).
- The distribution of keys is controlled completely by the group members. 

This is a difference to many other cloud storage providers. However, the administration of larger groups can become complex. This is where protocols such as MLS, which ensures the agreement and distribution of a shared key, would be of greater benefit:

> The core functionality of MLS is continuous group authenticated key exchange (AKE). As with other authenticated key exchange protocols (such as TLS), the participants in the protocol agree on a common secret value, and each participant can verify the identity of the other participants. That secret can then be used to protect messages sent from one participant in the group to the other participants using the MLS framing layer or can be exported for use with other protocols. ...

This is a simple, lightweight project; if you're looking for a more advanced solution, you can check out the [Encrypted Spaces](https://github.com/encrypted-spaces/prototype) project, for example. It has many more security features, such as authenticated data structures, and also takes misbehaving users into account. We mainly focus only on misbehaving servers. Die User müssen sich untereinander vertrauen.

## Features

- **End-to-End Encryption**: Files are encrypted using the [age](https://github.com/FiloSottile/age) encryption tool
- **Post Quantum Cryptography**
- **Data Rooms**: Organize files into logical data rooms
- **File Sharing**: Teile Dateien mit allen Mitgleidern eine Datenraums
- **Zero Knowledge**: Traue den Storage Server und dem Metadaten Speicher nicht.

## Design

Die Clients speichern alle Metadaten eines Dateraumes in einer Datei und verschlüsslen diese für alle Mitgleider eines Datenraums bevor diese Metadatendatei im API Server gespeichert wird. Die Dateien, die sich im Datenraum befinden, werden verschlüsslet auf einem eigene Storage (z.B. S3) gespeichert.

```mermaid
graph LR
    Client(("💻 Client"))
    APIServer{{⚙️ API Server}}
    Storage[("💾 Storage")]
    
    Client -->|Metadata<br/>Store/Retrieve| APIServer
    Client -->|Files<br/>Store/Retrieve| Storage
```

### Terms

- **Data Room**: All files available to a specific group are stored in a so-called Data Room. 
- **Data Room Metadata**: Alle Metadaten eines Datenraums werden in einer sogenannten Data Room Metadata Datei gespeichert.
- **File Secret**: Geheimnis, aus dem der Client Dateischlüssel und den zufälligen Speicherdateinamen ableitet.
- **Data Room members**: Mitgleider die auf alle Daten in einen Datenraum zugreifen können. Genauer: [age](https://github.com/FiloSottile/age) recipients of the encrypted Data Room Metadata

### Membership Model

Die Empfängerliste der Data Room Metadata enthält ausschließlich die Mitglieder des jeweiligen Datenraums. Nur sie können diese Metadaten entschlüsseln und dadurch auf die Dateischlüssel zugreifen.

Beim Hinzufügen eines Nutzers zu einem Datenraum wird dieser in die Empfängerliste der Data Room Metadata aufgenommen; die Datei wird anschließend für die aktualisierte Empfängerliste neu verschlüsselt.

Beim Entfernen aus einem einzelnen Datenraum wird der Nutzer aus dessen Empfängerliste entfernt und die Data Room Metadata neu verschlüsselt. Bereits heruntergeladene Dateien oder bekannte Dateischlüssel lassen sich dadurch nicht nachträglich unzugänglich machen.

### Client

Da dem API und Storage Server nicht vertraut wird, befindet sich der größte Teil der Logik und insbesondere der Kryptografie im Client. Alle Metadaten (z.B. Dateinamen) werden in einer Datenraum Metadatei auf dem API Server gespeichert. Diese Datei kann der Client herunterladen und entschlüsselen und bekommt somit Zugriff auf alle Dateien im Datenraum. Für Änderung dieser Metadaten Dateien wird als Autorisierung [HTTP Message Signatures](https://datatracker.ietf.org/doc/html/rfc9421) verwendet, wobei sich die private Key in den Metadaten Dateien befindet.
Jeder User hat sein eigenes [age](https://github.com/FiloSottile/age) Key Pair. 
Um User zu einen Dateraum hinzuzufügen oder zu entfernen. Werden die Datenraum Metadaten Dateien mit der neuen Gruppe an age recipients verschlüsselt, wobei sich alle age recipients ebenfalls in der Datenraum Metadaten Dateien gespeichert werden, so dass Mitgliederverwaltung eines Dateraumes sehr effizient ist. 

### Cryptography

#### Primitives
- **KDF**: HKDF or [cSHAKE](https://www.nist.gov/publications/sha-3-derived-functions-cshake-kmac-tuplehash-and-parallelhash)
- **Encryption**: [age](https://github.com/FiloSottile/age) and age plugins
- **Signature Algorithms**: notwendig für [HTTP Message Signatures](https://datatracker.ietf.org/doc/html/rfc9421) und wie im RFC angegeben

#### Metadata Encryption

The following information is stored in the Data Room Metadata file:

- The Version of the Data Room Metadata file
- The actual file names of the files stored in the Data Room
- the file secret, which is used to derive via KDF the file key used to encrypt the file and the filename under which the file is stored in the storage system.
- All age Recipients (public age keys), i.e., all group members
- The private Key for [HTTP Message Signatures](https://datatracker.ietf.org/doc/html/rfc9421)

**Data Room Metadata structure:**

```json
{
    "Version": "<VERSION_OF_THIS_JSON>",
    "Keys": {
        "<FILE_NAME_1>": "<FILE_SECRET_1>",
        "<FILE_NAME_2>": "<FILE_SECRET_2>",
        ...
    },
    "Recipients": ["<AGE_RECIPIENT_1>", "<AGE_RECIPIENT_2>", ...],
    "PrivKeyHttpSig": "<PRIVATE_KEY_HTTP_MESSAGE_SIGNATURE>"
}
```

The metadata is encrypted for all age recipients, with the age recipients themselves also included in the metadata. Dadurch kann die Recipients Liste nicht einfach von Angreifer verändert werden. Es müsste die komplette Data Room Metadata Datei ersetzt werden. Für die Änderung der Data Room files muss der API Request mit [HTTP Message Signatures](https://datatracker.ietf.org/doc/html/rfc9421) signiert werden. Das weist den Besitz des in den Metadaten gespeicherten Schlüssels nach. Da alle Mitglieder denselben Schlüssel erhalten, kann der Server damit jedoch nicht unterscheiden, welches Mitglied eine Änderung vorgenommen hat.
All age recipients who can decrypt the Data Room Metadata have access to all files in the Data Room and are known as Data Room members.

Den Datenraum Metadata File kann man z.B. mit mTLS absichern, wobei man erwähnen muss, dass nur ein User aus der Recipients List die Datei entschlüsseln kann.


#### File Encryption

All files are encrypted and stored with a random name in an untrusted storage (e.g., an S3 bucket). The random file name is generated using a KDF from the File Secret. The [age](https://github.com/FiloSottile/age) plugin [age-plugin-xchacha20poly1305](https://github.com/stsch9/age-plugin-xchacha20poly1305) is used for file encryption.

#### Key Distribution

Jeder User, der die Data Room metadata Dateien herunterladen kann und zudem in den recipients der Data Room metadata Datei enthalten ist, kann diese Datei entschlüsseln und hat so Zugriff auf alle File Keys und kann mit dem private key used for [HTTP Message Signatures](https://datatracker.ietf.org/doc/html/rfc9421) auch die gewünschten Dateien vom Storage herunterladen und entschlüsseln. D.h. [HTTP Message Signatures](https://datatracker.ietf.org/doc/html/rfc9421 wird auch für die Authnetifizierung am Storage verwendet. Soll ein User Zugriff auf einen Datenraum bekommen, so muss er lediglich in die recipients Liste der Data Room Metadate Datei hinzugefügt werden und die Dateien muss mit dem zusätzlichen recipient neu verschlüssselt werden. Daher ist die Key verteilung für einen User sehr effizient.


#### Key Rotation

Soll ein User Zugriff auf einen Datenraum verlieren und soll aus einem anderen Grund eine Key Rotation erfolgen, so wird die Data Room Matadat Detei neu verschlüsselt, der private Key für [HTTP Message Signatures](https://datatracker.ietf.org/doc/html/rfc9421) authentication getausscht und ggf. die recipeints Liste angepasst. Dabei erfolgt die Authentifizierung für den API Request zur Änderung der Data Room Metadata Datei mit dem alten private Key (Der User beweist damit der API, dass er die Data Room Metadata entschlüsseln kann und damit Zugriff auf den alten private Key hat). Für bestehnde Dateien wird der file key nicht getauscht. Das heißt: Wer bereits Schlüssel oder verschlüsselte Dateien besitzt, kann gespeicherte Kopien weiterhin entschlüsseln. Der Schutz gilt also nur für zukünftige Dateien. Allerdings muss man erwähnen, dass die Authentifiziereung am Storage Server mit dem neuen [HTTP Message Signatures] Key erfolgt, den der entfernte User nicht mehr kennen. Entfernte User können sich nach dem Tausch des private Keys nicht mehr am Storage per [HTTP Message Signatures](https://datatracker.ietf.org/doc/html/rfc9421) authnetifizieren, aber sie könnnten noch den File Key kennen. Für neue Dateien ist dies nicht mehr der Fall.
Analog zur Key Verteilung ist eine Key Rotation sehr effizient.

#### Age Recipients

The users (age recipients) use post-quantum age key pairs. Die public keys können z.B. in einem Transparent Keyserver gespeichert werden (siehe https://words.filippo.io/keyserver-tlog/)

#### Rescue Key
Um Datenverlust zu verhindern, kann man die Base Medata Datei und die Data Room Metadata Dateien zusätzlich mit einem rescue age Key verschlüsslen oder man verwendet ein Age Plugin wie z.B. [age-plugin-vault](https://github.com/stsch9/age-plugin-vault) oder [age-plugin-sss](https://github.com/olastor/age-plugin-sss). 

Auch würde es Sinn machen die einzelnen Dateien nicht nur mit [age-plugin-xchacha20poly1305](https://github.com/stsch9/age-plugin-xchacha20poly1305) zu verschlüsselen, sondern auch mit einem Rescue Key wie oben beschrieben. Dies würde bei einem Verlust der Base Medata Datei und die Data Room Metadata Dateien auch der Verlust der Dateien verhindern.

#### Post Quantum
Da nur Post-quantum recipients und symmetrische Verschlüssung verwendet wird ist diese Lösung post quantum safe. Lediglich für [HTTP Message Signatures](https://datatracker.ietf.org/doc/html/rfc9421) werden noch nicht post quantum safe cryptografie verwendet. Dies ist abber nicht von dem "store now decrypt later" Problem betroffen.


### API Server

The API server is used to store the encrypted metadata (Base Metadata und Data-Room-Metadata). The server does not receive any information about the metadata mit Ausnahmen des Names der Datenraum Metadaten Datei. Die verschlüsselten Dateien eines jeden Datenraums werden in einem seperaten Storage gespeichert, z.B. S3 Storage. In Prinzip ist der API Server ein Service der Dateien speichert und zum Download bereitstellt mit folgenden Besonderheiten:

Für jede Datei speichert der Server ein Public Key für [HTTP Message Signatures](https://datatracker.ietf.org/doc/html/rfc9421)

Eine neue Datei kann nur hochgeladen werden, wenn der Client mit [HTTP Message Signatures](https://datatracker.ietf.org/doc/html/rfc9421) den Besitz des privatze Keys der Base Metadata Datei nachweisen kann.

Änderungen an den Dateien dürfen nur akzeptiert werden, wenn der Client den Besitz des aktuell gültigen Schlüssels nachweist. Dafür wird HTTP Message Signatures nach RFC 9421 verwendet.

Zudem prüft der API Server beim Upload/Änderung einer Datei immer die Version. D.h. er vergleicht die eigene gespeicherte Version mit der Version, die der Client mitliefert.

Weiter wir ein Lock Mechanismus verändert, um bei der Änderung von Dateien inconsistencies zu vermeiden (siehe unten).

Ein Schlüsselwechsel darf nur mit dem bisher gültigen privaten Schlüssel autorisiert werden. 

The storage reverse proxy (see below) also uses the same public key for [HTTP Message Signatures](https://datatracker.ietf.org/doc/html/rfc9421) authentication by retrieving the public key via an HTTP request. D.h. der API Server stellt eine API Endpoint bereit, um für jede Datei den öffentlichen Schlüssel abfragen zu können.

Den Download von Dateien kann man z.B. mit mTLS absichern, wobei man erwähnen muss, dass nur ein User aus der Recipients List die Datei entschlüsseln kann. Eine Authentifizierung per [HTTP Message Signatures](https://datatracker.ietf.org/doc/html/rfc9421) macht für den Download keinen Sinn, da zuerst die Datenraum Metadaten Datei zuerst heruntergeladen und entschlüsselt werden muss, um an den private key für die [HTTP Message Signatures](https://datatracker.ietf.org/doc/html/rfc9421) zu gelangen.

- **Metadata**: Stored in a database (`API.DBPath`, e.g., `filemeta.db`) in the bucket `API.MetaBucket` (default: `filemeta`).
  Contains:
  - `UUID`
  - `FileName` (string)
  - `Version` (uint64, incremental)
  - `LockToken` (Base64, 32-byte random value)
  - `LockExpiry` (timestamp)
  - `PublicKey` (public key for [HTTP Message Signatures](https://datatracker.ietf.org/doc/html/rfc9421) authentication)

#### Locking Mechanism

To prevent inconsistencies in the DataroomMeta file and ensure that no two parties can edit it simultaneously, a lock mechanism is implemented via the API server:

- When a client needs to update the DataroomMeta file (e.g., during file upload, deletion, or recipient changes), it first acquires a lock on the DataroomMeta file via the API server
- Only one client can hold the lock at a time
- All other clients must wait until the lock is released
- After the update is complete and the new DataroomMeta file is uploaded and encrypted, the lock is released
- If the client wishes to modify the encrypted Data Room metadata file, the client must provide the version so that the API server can verify it and prevent any inconsistencies.
- The lock ensures atomic updates and prevents data corruption

If the age recipients (the group members) change, only the Data Room Meta file needs to be re-encrypted. All age recipients are also included in the DataroomMeta file, because when a change is made (e.g., new files are uploaded), the Data Room Meta file must also be updated and re-encrypted. The new Data Room Meta file is then encrypted to the age recipients contained in the DataroomMeta file.

### Storage

All files are encrypted and stored with a random name in an untrusted storage (e.g., an S3 Storage). Authentication is handled by a reverse proxy using [HTTP Message Signatures](https://datatracker.ietf.org/doc/html/rfc9421). The reverse proxy forwards upload, download and delete requests to the storage (e.g. S3 storage). The reverse proxy retrieves the public key from the API server via an HTTPS request. Der Client gibt dabei den Dateinamen, die im API Server gespeichert ist und zu der der public Key gehört, mit an, so dass der Resverse Proxy den passenden public Key vom API Server abfragen kann. 


## How it works

### Dataroom creation


- Check if dataroom already exists via API
- Read recipient list from local recipients file
- Generate HTTP Message Signatures keypair (privateKey, publicKey)
- Create `DataroomMeta` file with version, keys, recipients and privateKey
- Encrypt the `DataroomMeta` file for all recipients using streaming encryption
- Upload the encrypted `DataroomMeta` file via the API server with publicKey

### File upload

- Generate random file secret
- Derive filename and filekey from file secret using KDF
- Encrypt and upload file with derived filename into the Storage
- Acquire lock on the `DataroomMeta` file via API (get lockToken and version)
- Download and parse the `DataroomMeta` file
- Update `DataroomMeta` with new file information (filename, file secret)
- Increment `DataroomMeta` version
- Encrypt updated `DataroomMeta` for all recipients
- Upload updated and encrypted `DataroomMeta` file via API with lockToken, version. Auhtentication via [HTTP Message Signatures](https://datatracker.ietf.org/doc/html/rfc9421)

### File download

- Download and parse `DataroomMeta` file
- Verify file exists in `DataroomMeta.Keys`
- Create destination directory
- Derive filename and filekey from file secret using KDF
- Download file from Storage using derived filename
- Decrypt file stream using filekey
- Copy decrypted data to destination file

### File deletion

- Lock `DataroomMeta` file via API (get lockToken and version)
- Download and parse `DataroomMeta` file
- Verify file exists in `DataroomMeta.Keys` (unlock on failure)
- Remove file entry from `DataroomMeta.Keys`
- Increment `DataroomMeta` version
- Encrypt updated `DataroomMeta` for all recipients using streaming encryption
- Upload updated and encrypted `DataroomMeta` via API with lockToken and version. Auhtentication via [HTTP Message Signatures]
- Delete file from Storage using derived filename

### List files

- Download and parse `DataroomMeta` file
- Print all file entries from `DataroomMeta.Keys`

### List Recipients

- Download and parse `DataroomMeta` file
- Print all recipients from `DataroomMeta.Recipients`

### Change group members

- Read new recipients from local recipients file
- Lock `DataroomMeta` file via API (get lockToken and version)
- Download and parse `DataroomMeta` file
- Build old zk proof using existing privateKey and dataroom hash
- Generate new keypair for [HTTP Message Signatures]
- Update `DataroomMeta` with new recipients list and new privateKey
- Increment `DataroomMeta` version
- Encrypt updated `DataroomMeta` for new recipients
- Upload updated and encrypted `DataroomMeta` via API with lockToken, version, new publicKey. Auhtentication via [HTTP Message Signatures] with old private Key

## Security Considerations

Der private HTTP-Message-Signatures-Schlüssel wird mit allen Mitgliedern eines Datenraums geteilt. Jedes Mitglied kann daher Änderungen an den Datenraummetadaten autorisieren und gegenüber dem Storage als dieselbe Datenraum-Identität auftreten. Das ist eine bewusste Vertrauensannahme dieses Modells: Alle Mitglieder müssen einander vertrauen. Individuelle Berechtigungen und eine Zurechenbarkeit von Änderungen an einzelne Mitglieder bietet es nicht. Falls diese Eigenschaften benötigt werden, sind identitätsgebundene Schlüssel pro Mitglied oder eine separate Authentifizierung pro Mitglied erforderlich.


## License

This project is licensed under the Apache License 2.0. See the [LICENSE](LICENSE) file for details.


## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
