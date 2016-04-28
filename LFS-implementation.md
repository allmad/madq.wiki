LFS is stand for Log-structure FileSystem

LFS provides sequence writing and random reading. Every `Volume`  use their own LFS, every `Topic` belongs to same `Volume` will write together. It's lightweight enough to create thousands even millions of `Topics`  in one `Volume`.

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
  +----------------+---------------------+---------------------------+
  | Superblock [1] | Inode Table [47*32] | Indirect Inode Table [16] |
  +----------------+---------------------+---------------------------+
                   |     1,054 files     |      1,048,576 files      |
                   +---------------------+---------------------------+
  ```

* **Data Area**

  Size: unlimit

* **Superblock** (1 block)

  ```
  +---------+------------+-----------------+
  | Version | Checkpoint | Padding         |
  +---------+------------+-----------------+
  ```

  Checkpoint: the address of the last scaned which to create the index of Inode.

* **Indirect Inode Table** (1 block)

  ```
  +------------------------+
  | Address of Inode [512] |
  +------------------------+
  ```


* **Inode** (128 bytes)

  ```
  +-------------------------------------------------+
  |                   Inode Table                   |
  +---------+------------------+--------------------+
  | End [8] | BlockMeta [8*14] | Indirect Block [8] |
  +---------+------------------+--------------------+
  ```

  `Indirect Block` : the address of the lastest `Indirect Block`.

* **Indirect Block** (128 bytes)

  ```
                        +---------------------+          +---------------+
                        |      Size Range     |          |    12 * 8     |
  +-----------+---------+-----------+---------+----------+---------------+
  | Magic [4] | Ino [4] | Start [8] | End [8] | Prev [8] | BlockMeta [8] |
  +-----------+---------+-----------+---------+----------+---------------+
  ```

  * `Prev` : The address of previous `Indirect Block`
  * `BlockMeta` : padding [12bit] + length [52bit]

* **Root Directory**

  INode Number: `0` 

  Storing the mapping of `Name` and `INode Number`, as a file. Which will cache in memory.

  ```
  +-----------+------------------+
  | Name [28] | INode Number [4] |
  +-----------+------------------+
  | ...       | ...              |
  +-----------+------------------+
  ```

* more



## Goal

* Each files can be very large.



## Write

Flush every 10 Milliseconds.



