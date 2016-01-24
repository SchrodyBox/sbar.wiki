About This Document
===================

This document outlines the block-based storage system within an sbar file, including the meta information attributed to each block and the way blocks are indexed internally. The goal is to enable random reads _and writes_ to locations within an sbar file without requiring the entire file to be reparsed and rewritten.

The formatting is similar in ways and inspired by the likes of [asar](https://github.com/atom/asar), [phar](http://php.net/manual/en/book.phar.php), tar, and even the proposed spec for [duplicity](http://duplicity.nongnu.org/new_format.html).

Block Formatting
======================

The archive will have one level of formatting. The archive will look like a header, a collections of file blocks, and a footer. The collections of blocks hold the important archive data, usually in compressed and/or encrypted form. The header merely contains a pointer to the location of the footer, and the footer contains high-level meta information about the archive and its contents.

At the outer, or block, level, the file will look like this:

```
 ________________
|     header     |
 ----------------

 ________________
|  block header  |
|----------------|
|     block      |
 ----------------
|  block footer  |
 ----------------

 ________________
|  block header  |
|----------------|
|     block      |
 ----------------
|  block footer  |
 ----------------

 ________________
|     footer     |
 ----------------
```

- The archive header will be a fixed-length field of 16-32 bytes defining the size of block headers, the format version, and the position of the footer element at the end of the file
- Individual block headers will be fixed length fields of 16-32 bytes (defined by the archive header) and will contain the length of the following block and a SHA1 hash of the block for integrity testing
- Blocks themselves are variable length (with a maximum size of 64MB)
- Block footers will be fixed length fields of 16-32 bytes (defined by the archive header) and will contain a redundant SHA1 hash and, optionally the offset of the _next_ block for the file (in case a file spans multiple blocks).
- The archive footer will contain information about how each block is encoded (compressed), information about the archive itself (create date, owner, title, etc), and a map of encryption keys for individual blocks (if encrypted).

An example archive header would be in the format:

```
| String: "!sb" | UInt8: version | UInt32: header_size | UInt64: footer_offset | padding |
```

An example block header would be in the format:

```
| UInt32: block_size | String: SHA Hash | padding |
```

An example block footer would be in the format:

```
| String: SHA Hash | padding |
```

Or, optionally:

```
| String: SHA Hash | UInt32: next_block_offset | padding |
```

Meta Formatting
===============

The archive footer will be a text string encoded in JSON as follows:

```
{
   "files": {
      "dir1": {
         "files": {}
      },
      "dir2" : {
         "files": {
           "innerdir": {
             "files": {
               "file1": {
                 "offset": "0",
                 "size": 100,
                 "executable": true,
                 "compression": "gzip",
                 "encryption": "aes256",
                 "keys": {
                   "43:51:43:a1:b5:fc:8b:b7:0a:3a:a9:b1:0f:66:73:a8": "AfD5ryP2Wf1w3b/Qy5RDP64JZ/xP4m4ohkInh1WGpY0Dr+D+8BQZZfUJ2tAs9IdorIVAU/IFXpb5jbP71BaGWV8qPa1EnaCyZDz1JwrrCFlezZXgxaHGgOpz+sBR2EUN42CTc1jWsKQJqdK6IRMPv56IRvMpW/hdtz69zy666tk="
                 }
               },
               "file2": {
                 "offset": "100",
                 "size": 100,
                 "executable": true,
                 "compression": "gzip",
                 "encryption": "none"
               }
             }
           }
         }
      }
   }
}
```

Benefits
========

- **Random access:** Unlike a traditionally-compressed archive, an application can grab a file in the _middle_ of the archive without uncompressing everything. To do this, seek to the archive footer, read the offset of the desired file, and scan for the appropriate file block.
- **Random write:** Since the archive meta information is contained in memory, new files can be added to the archive at the end of the current block list, leaving the meta information to then be re-serialized and appended after writing. If a file is modified and the new block size is the same or smaller as it was before, it can be modified in place. If a file is modified and the new block size is _larger_, it can _begin_ writing in place and, when the pointer reaches the end of the existing block, a new block can be created and referenced by the previous block footer.
- **Flexibility**: With metadata in a JSON format, encoding new information (or expanding the format in the future) will be easy.