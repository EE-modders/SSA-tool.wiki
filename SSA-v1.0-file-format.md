# SSA v1.0 file format

by zocker_160

**everything is in little endian**

## Header
length: 16 bytes

| type | name | description ||
| :--: | :--: | :--: | :-: |
| u32 | magic number | should always match `0x73736172` or `rass` |
| u32 | version major |
| u32 | version minor |
| u32 | data start offset | relative offset where the data block starts | (1) |

(1) **relative** offset **after** or **excluding** the header -> absolute offset is `data start offset` + `length of header`

after the header there is a list of files, which consists of one file entry for each file inside the SSA archive

## File entry

| type | name | description ||
| :--: | :--: | :--: | :-: |
| u32 | path length | length of the path + filename + `0x00` (delimiter ?) | (2)
| String | path + filename || (2)
| u8 | delimiter | `0x00`
| u32 | file start offset | offset where the *first* byte of the file is located | (3)
| u32 | file end offset | offset where the *last* byte of the file is located | (3)
| u32 | file size | file size in bytes |

(2) the actual path+filename length (without delimiter) is `path length` - 1

(3) **important**: this is the absolute offset **including** the header

## intermediate / additional file information

| type | name | description ||
| :--: | :--: | :--: | :-: |
| u32 | unknown |
| u32 | length string1 |
| String | string1 | `Timestamp` label (?) |
| u32 | length string2 |
| String | string2 | timestamp value (?) |

## Data block

contains all files one after the other