LFS is stand for Log-structure FileSystem

* **What's the problems that without LFS?**  
Current implementation of topic is not lightweight enough. It's hard to create millions of topics in one process cause by some limitation from kernel.

* **Do we really needs millions of topics?**  
i.e. instant messaging, if we create one or more topics for every users and it has millions of users, so we need to create and maintain millions of topics. 

* **Why we can create millions of topics via LFS**  
We abstract a directory to a `volume`. A `volume` can has multiple `files`(topics). No matter how many `files` which `volume` has, `volume` do not need to open file descriptions for each files.

## Layout

* Area
```
+---------------------------+------------------------------------------+
| Reserved Area (64 blocks) | Data Area (all of remaining blocks)      |
+---------------------------+------------------------------------------+
```

* Superblock  
  `fsmq` store metadata of volume on a big block called Superblock, only Superblock can stored in `Reserved Area`. We also store `InodeIndex`s in `IndirectSuperblock`, which `Superblock.IndirectAddr` pointing to.  
  ```{go}
  type Superblock struct {
      MetaData struct {
          ByteOrder  int64 // 0: little endian, 1: big endian
          Version    int64
          BlockBit   int64
          CheckPoint int64
      }
      // padding to 1024
      IndirectAddr []int64
  }
  ```


* `IndirectSuperblock` store in `Data Area`, contains a number of `InodeIndex` so its size can just fits a block.
  ```{go}
  type IndirectSuperblock []InodeIndex
  type InodeIndex struct {
      Name    InodeName
      Address int64
  }
  type InodeName [24]byte
  ```