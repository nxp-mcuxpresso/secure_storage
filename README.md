---
orphan: true
---

# Secure Storage (PSA ITS)

The `secure_storage` middleware implements the PSA Internal Trusted Storage
(ITS) API (`psa/internal_trusted_storage.h`). The PSA Crypto core uses ITS to
store persistent keys (`PSA_KEY_PERSISTENCE_DEFAULT`). Applications can also
call the ITS API directly.

The middleware is ported from the Zephyr `secure_storage` subsystem. The
Zephyr sources are in `zephyr/`. The MCUXpresso SDK store back ends are in
`src/its/store/`.

ITS is a persistence layer, not a security boundary. How well the stored data
is protected depends on the selected transform, the key provider, and the
device.

## Implementation modes

Select one of the following:

| Component | Description |
| --- | --- |
| `MCUX_COMPONENT_middleware.SECURE_STORAGE_ITS_IMPLEMENTATION` | Transform + store. Each entry is protected by the transform module before it is written. |
| `MCUX_COMPONENT_middleware.SECURE_STORAGE_ITS_IMPLEMENTATION_WITH_ONLY_STORE` | Store only. Entries are written without a transform. Use this when a security subsystem already protects the data, for example opaque key blobs. |

## Store back ends

| Component | Description |
| --- | --- |
| `MCUX_COMPONENT_middleware.SECURE_STORAGE_ITS_STORE_IMPLEMENTATION_LITTLEFS` | Stores each entry as a file on LittleFS. The directory is set by `SECURE_STORAGE_ITS_STORE_LITTLEFS_PREFIX` (default `its`). |
| `MCUX_COMPONENT_middleware.SECURE_STORAGE_ITS_STORE_IMPLEMENTATION_FATFS` | Stores each entry as a file on FatFS. The directory is set by `SECURE_STORAGE_ITS_STORE_FATFS_PREFIX` (default `its/`). |
| `MCUX_COMPONENT_middleware.SECURE_STORAGE_ITS_STORE_IMPLEMENTATION_CUSTOM` | Your own back end. Implement `secure_storage_its_store_set()`, `secure_storage_its_store_get()` and `secure_storage_its_store_remove()` declared in `<internal/zephyr/secure_storage/its/store.h>`. |

## Transform

With the transform + store mode, the AEAD transform
(`MCUX_COMPONENT_middleware.SECURE_STORAGE_ITS_TRANSFORM_IMPLEMENTATION_AEAD`)
encrypts and authenticates each entry. The scheme is AES-GCM (default) or
ChaCha20-Poly1305.

> **Warning:** The default key providers derive the AEAD key from the device
> ID or from the entry UID. Both are marked as not secure: the inputs may be
> readable or guessable. With these providers the transform protects against
> corruption and casual inspection, not against an attacker. For real
> protection, select the custom key provider
> (`SECURE_STORAGE_ITS_TRANSFORM_AEAD_KEY_PROVIDER_CUSTOM`) and derive the key
> from a hardware key, or keep long-term secrets in an opaque PSA key location.

## Other options

* `SECURE_STORAGE_ITS_MAX_DATA_SIZE` - maximum size of one entry in bytes
  (default 256). Larger values increase stack usage.
* `SECURE_STORAGE_64_BIT_UID` - use a 64-bit `psa_storage_uid_t` instead of the
  default 30-bit UID range.

## Zephyr

In Zephyr, use the native `CONFIG_SECURE_STORAGE` subsystem and its store and
transform implementations. See the
[Zephyr secure storage documentation](https://docs.zephyrproject.org/latest/services/storage/secure_storage/index.html).
