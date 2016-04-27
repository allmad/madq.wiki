LFS is stand for Log-structure FileSystem

LFS provides sequence disk write and random disk read. Every `Volume`  use their own LFS, every `Topic` belongs to same `Volume` will write together. It's lightweight enough to create thousands even millions of `Topics`  in one `Volume`.

## Concept

* **Block**

  4k bytes

* **Overview**

  ```
  +---------------+------------------------------------------+
  | Reserved Area | Data Area                                |
  +---------------+------------------------------------------+
  ```

* **Reserved Area** (64 blocks)

  ```
  +----------------+-----------------+--------------------------+
  | Superblock [1] | InodeTable [47] | Indirect InodeTable [16] |
  +----------------+-----------------+--------------------------+
                   |   6,016 files   |     1,048,576 files      |
                   +-----------------+--------------------------+
  ```

* **Data Area**

  Size: unlimit

* **Superblock** (1 block)

  ```
  +---------+------------------------------+
  | Version | padding                      |
  +---------+------------------------------+
  ```

* **InodeTable** (1 block)

  Each InodeTable can store 128 files.

  ```
  +------------------+
  | InodeIndex [128] |
  +------------------+
  ```

* **Indirect InodeTable** (1 block)

  ```
  +-----------------------------+
  | Address of InodeIndex [512] |
  +-----------------------------+
  ```

  The Address of Indirect InodeTable is pointed to `Data Area`, it means those `InodeIndex` are stored in `Data Area` instead of `Reserved Area`

* **InodeIndex** (32 bytes)

  ```
  +------+---------+
  | Name | Address |
  +------+---------+
  |  24  |    8    |
  +------+---------+
  ```