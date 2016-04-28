LFS is stand for Log-structure FileSystem

LFS provides sequence writing and random reading. Every `Volume`  use their own LFS, every `Topic` belongs to same `Volume` will be write together. It's lightweight enough to create thousands even millions of `Topics`  in one `Volume`.

## Concept

* **Block** (4KB)


* **Overview**

  ```
  +---------------+------------------------------------------+
  | Reserved Area | Data Area                                |
  +---------------+------------------------------------------+
  ```

* **Reserved Area** (64 blocks = 256 KB)

  ```
  +----------------+---------------------+---------------------------+
  | Superblock [1] | Inode Table [47*32] | Indirect Inode Table [16] |
  +----------------+---------------------+---------------------------+
                   |     1,054 files     |      1,048,576 files      |
                   +---------------------+---------------------------+
  ```
  Data in `Reserved Area` can overwrite directly (write whole area every 1 minute).

* **Data Area**

  data modified by append

* **Superblock** (1 block)

  ```
  +---------+------------+-----------------+
  | Version | Checkpoint | Padding         |
  +---------+------------+-----------------+
  ```

  Checkpoint: the address of the last scaned which to create the index of Inode.


* **Inode** (128 bytes)

  ```
  +-------------------------------------------------------------+
  |             Inode Table [32 Inode / block]                  |
  +-----------+---------+------------------+--------------------+
  | Create[8] | End [8] | BlockMeta [8*13] | Indirect Block [8] |
  +-----------+---------+------------------+--------------------+
  | ...       | ...     | ...              | ...                |
  +-----------+---------+------------------+--------------------+
  ```

  `Indirect Block` : the address of the lastest `Indirect Block`.

  > Modified by overwritten

* **Indirect Inode Table**

  ```
  +--------------------------------------+
  | Indirect Inode Table [512 / block]   |
  +--------------------------------------+
  | address to `Indirect Inode` [8]      |
  +--------------------------------------+
  | ...                                  |
  +--------------------------------------+
  ```

* **Indirect Inode** (128 byte)

  ```
  +----------+-----------+--------+-----------------+-------------------+
  | Magic[4] | Create[8] | End[4] | BlockMeta[8*13] | Indirect Block[8] |
  +----------+-----------+--------+-----------------+-------------------+
  ```

  > `Indirect Inode` can modified by append to Data Area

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





## Write Behaviour

* When to flush?

  At least 10 ms to buffer or the buffer is full. 

* Buffer

  There is only one buffer for each Volume and its size is 8MB.

  Multiple data blocks which belongs to different files can write to the same buffer but they are separated by Block. For example:

  1. write 10 bytes to `/a`

     ```
     +---------+
     | block 1 |
     +---------+
     | 10 / 4k |
     +---------+
     ```

  2. write 13 bytes to `/b`

     ```
     +---------+---------+
     | block 1 | block 2 |
     +---------+---------+
     | 10 / 4k | 13 / 4k |
     +---------+---------+
     ```

  3. write 2038 bytes to `/a` again

     ```
     +---------+---------+
     | block 1 | block 2 |
     +---------+---------+
     | 2k / 4k | 13 / 4k |
     +---------+---------+
     ```

  4. write 3k bytes to `/a` again

     ```
     +---------+---------+---------+
     | block 1 | block 2 | block 3 |
     +---------+---------+---------+
     | 4k / 4k | 13 / 4k | 1k / 4k |
     +---------+---------+---------+
     |   /a    |   /b    |   /a    |
     +---------+---------+---------+
     ```

* Appending Inode

  When it's going to flush to disk, Inode will try to append to block which belongs to the file that Inode points to. If there is not enough space to fit a Inode (less than 128B), it will appends to the last block.

* Inode Index

  The index of Inode will be updated periodicity (1 mins). 

  1. update checkpoint to the current length of blocks to `Reserved Area (in memory)`
  2. update the lastest `Indirect Block` for each Inode
  3. update addresses of the lastest `Indirect Inode`
  4. write whole `Reserved Area` to disk

  ​

## Read Behaviour

* ReadAt(TopicName string, Offset int64, data []byte) (int, error)

  1. Read the content of `Root Directory` , get the inode number by `TopicName`.
  2. According to the inode number, find inode from `Inode Table`/`Indirect Inode Table` .
  3. If we can find the block address in `Inode`/`Indirect Inode`, just get it. If not, we need to follow the `Inode.IndirectBlock` one by one to determine the address of the block.
  4. copy the data to `data` .

* Read from buffer

  The newest data maybe still buffering in memory, which can't be found in disk. So buffer need to be readable as it's persist in disk.



## Garbage Collection

* Root Directory

  rewrite a new one in the front.

* Indirect Inode

  write a new one and modify `Indirect Inode Table`



