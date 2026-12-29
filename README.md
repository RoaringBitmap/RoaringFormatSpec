# RoaringFormatSpec : specification of the compressed-bitmap Roaring formats

This specification is also available as a web site: https://roaringbitmap.github.io/RoaringFormatSpec/




- [Standard 32-bit Roaring Bitmap](#standard-32-bit-roaring-bitmap)
  * [General layout](#general-layout)
    + [1. Cookie header](#1-cookie-header)
    + [2. Descriptive header](#2-descriptive-header)
    + [3. Offset header](#3-offset-header)
    + [4. Container storage](#4-container-storage)
  * [Worked example](#worked-example)
  * [Isomorphism to its binary representation](#isomorphism-to-its-binary-representation)
  * [Testing](#testing)
  * [Reference implementations](#reference-implementations)
  * [Sample Java source code](#sample-java-source-code)
  * [Sample C source code](#sample-c-source-code)
  * [Unsigned integers in Java](#unsigned-integers-in-java)
- [Extension for 64-bit implementations](#extension-for-64-bit-implementations)
  * [General layout](#general-layout-1)
  * [Unsigned longs in Java](#unsigned-longs-in-java)
  * [Alternative 64-bit implementations](#alternative-64-bit-implementations)
- [Kaitai Struct Definitions](#kaitai-struct-definitions)


# Standard 32-bit Roaring Bitmap


Roaring bitmaps are used by several important systems:

*   [Apache Lucene](http://lucene.apache.org/core/) and derivative systems such as Solr and [Elastic](https://www.elastic.co/),
*   [Apache Druid](https://druid.apache.org),
*   [Apache Spark](http://spark.apache.org),
*   [Apache Hive](http://hive.apache.org),
*   [Apache Tez](http://tez.apache.org),
*   [Apache Pinot](https://pinot.apache.org),
*   [Netflix Atlas](https://github.com/Netflix/atlas),
*   [OpenSearchServer](http://www.opensearchserver.com),
*   [Cloud Torrent](https://github.com/jpillora/cloud-torrent),
*   [Whoosh](https://pypi.python.org/pypi/Whoosh/),
*   [Pilosa](https://www.pilosa.com/),
*   [Jive Miru](https://github.com/jivesoftware/miru),
*   [Microsoft Visual Studio Team Services (VSTS)](https://www.visualstudio.com/team-services/),
*   eBay's [Apache Kylin](http://kylin.io).

Many of these systems use the following interoperable format.

This specification assumes that you are familiar with Roaring bitmaps. Please refer to the following paper for details on the design rationale:

- Daniel Lemire, Gregory Ssi-Yan-Kai, Owen Kaser, [Consistently faster and smaller compressed bitmaps with Roaring](https://arxiv.org/abs/1603.06549), Software: Practice and Experience, Volume 46, Issue 11, pages 1547-1569, November 2016

Let us recap that Roaring bitmaps are designed to store sets of 32-bit (unsigned) integers. Thus a Roaring bitmap can contain up to 4294967296 integers. They are made of three types of 16-bit containers: array, bitset and run containers. There are between 1 and 65536 (inclusively) containers. Each container has a cardinality (value in [1, 65536]), and it has a 16-bit most significant value (also called "key") in [0,65536). All containers are non-empty.

![A 32-bit value is split into a 16-bit key and a 16-bit low part; each container is an array, a bitset or a run container](figures/partition.svg)

## General layout

All words are written using little endian encoding.

The layout is designed so that random access to the data is possible without materializing the bitmap in memory while being storage efficient.

- There is an initial "cookie header" which allows us to recognize that the bit stream is a roaring bitmap and gather some minimal information;
- The cookie header is followed by a "descriptive header" which describes the containers;
- Depending on the cookie header, there is an offset header to allow fast random access to the stored containers;
- The header is followed by the containers, serialized one by one.

Throughout, we use the following constants :

- SERIAL_COOKIE_NO_RUNCONTAINER = 12346,
- SERIAL_COOKIE = 12347,
- NO_OFFSET_THRESHOLD = 4

The diagram below summarizes the two possible layouts, depending on the cookie, and the encoding of each type of container. Parts with a dashed outline are optional.

![Layout of a serialized 32-bit Roaring bitmap](figures/layout.svg)

### 1. Cookie header

The cookie header spans either 64 bits or 32 bits followed by a variable number of bytes.

1. If the first 32 bits take the value SERIAL_COOKIE_NO_RUNCONTAINER, then no container part of the Roaring bitmap can be of type "run" (only array and bitset containers are allowed). When the cookie has this particular value, the next 32 bits are used to store an integer representing the number of containers. If the bitmap is empty (i.e., it has no container), then you should choose this cookie header. In this scenario, the cookie header uses 64 bits.
2. The 16 least significant bits of the 32-bit cookie have value SERIAL_COOKIE. In that case, the 16 most significant bits of the 32-bit cookie are used to store the number of containers minus 1. That is, if you shift right by 16 the cookie and add 1, you get the number of containers. Let ``size`` be the number of containers. Then we store ``(size + 7) / 8`` bytes, following the initial 32 bits, as a bitset to indicate whether each of the containers is a run container (bit set to 1) or not (bit set to 0). The first (least significant) bit of the first byte corresponds to the first stored container and so forth. In this scenario, the cookie header uses 32 bits followed by ``(size + 7) / 8`` bytes.

Thus it follows that the least significant 16 bits of the first 32 bits of a serialized bitmap should either have the value SERIAL_COOKIE_NO_RUNCONTAINER or the value SERIAL_COOKIE. In other cases, we should abort the decoding.

After scanning the cookie header, we know how many containers are present in the bitmap.

### 2. Descriptive header

The cookie header is followed by a descriptive header. For each container, we store
the key (16 most significant bits) along with the cardinality minus 1, using 16  bits
for each value (for a total of 32 bits per container).

Thus, if there are x containers, the descriptive header will contain 32 x bits or 4 x bytes.

After scanning the descriptive header, we know the type of each container. Indeed,
if the cookie took value SERIAL_COOKIE, then we had a bitset telling us which containers
are run containers; otherwise, we know that there are no run containers. For the containers
that are not run containers, then we use the cardinality to determine the type: a
cardinality of up to and including 4096 indicates an array container whereas a cardinality above
4096 indicates a bitset container.

### 3. Offset header

If and only if one of these is true

1. the cookie takes value SERIAL_COOKIE_NO_RUNCONTAINER
2. the cookie takes the value SERIAL_COOKIE *and* there are at least NO_OFFSET_THRESHOLD containers, 

then we store  (using a 32-bit value) the location (in bytes) of the container from the beginning of the stream (starting
with the cookie) for each container.

### 4. Container storage

The containers are then stored one after the other.
- For array containers, we store a sorted list of 16-bit unsigned integer values corresponding to the array container. So if there are x values in the array container, 2 x bytes are used.
- Bitset containers are stored using exactly 8192 bytes (8 KiB) using a bitset serialized with 64-bit words. Thus, for example, if value j is present, then word j/64 (starting at word 0) will have its (j%64) least significant bit set to 1 (starting at bit 0).
- A run container is serialized as a 16-bit integer indicating the number of runs, followed by a pair of 16-bit values for each run. Runs are non-overlapping and sorted. Thus a run container with x runs will use 2 + 4 x bytes. Each pair of 16-bit values contains the starting index of the run followed by the length of the run minus 1. That is,  we interleave values and lengths, so that if you have the values 11,12,13,14,15, you store that as 11,4 where 4 means that beyond 11 itself, there are  4 contiguous values that follow. Other example: e.g., 1,10, 20,0, 31,2 would be a concise representation of 1, 2, ..., 11, 20, 31, 32, 33

#### Recommended limit on the number of runs

A run container with x runs uses 2 + 4 x bytes, whereas a bitset container always uses 8192 bytes. A run container is therefore no larger than the equivalent bitset container only if it has at most 2047 runs (2 + 4 × 2047 = 8190 bytes); with 2048 runs, it uses 8194 bytes. A container may hold up to 32768 runs (alternating present and absent values), which would take 131074 bytes, sixteen times the size of a bitset container.

Implementations should not produce run containers with more than 2047 runs. When an operation (such as adding or removing a value) would leave a run container with more than 2047 runs, implementations should convert it to an array container (if its cardinality is at most 4096) or to a bitset container. More generally, a run container is only worthwhile if it is no larger than both the bitset container (8192 bytes) and the array container (2 c bytes for cardinality c) holding the same values.

This is a recommendation for writers. The format itself allows any number of runs, so readers must still accept run containers with more than 2047 runs.

## Worked example

Consider the set made of the values 5, 10 and 1000, together with all 100 values in [131072, 131172), that is, from 2 × 65536 to 2 × 65536 + 99. The first three values share the key 0 and form an array container. The other values share the key 2 and form a run container made of a single run. With run containers, we use the SERIAL_COOKIE cookie. Since there are only two containers (fewer than NO_OFFSET_THRESHOLD), there is no offset header. The bitmap is serialized in 25 bytes:

![Byte-by-byte serialization of a small bitmap](figures/example.svg)

```
3b 30 01 00   cookie: 12347 | ((2 - 1) << 16)
02            run flags: container 1 is a run container
00 00 02 00   key 0, cardinality - 1 = 2
02 00 63 00   key 2, cardinality - 1 = 99
05 00 0a 00 e8 03   array container: 5, 10, 1000
01 00 00 00 63 00   run container: 1 run, start 0, length - 1 = 99
```

## Isomorphism to its binary representation

A bitmap without run container can be stored in two different manners, with the SERIAL_COOKIE_NO_RUNCONTAINER cookie or with the SERIAL_COOKIE cookie. This means that you may find two different serialization for the exact same bitmap. Thus, in general, you may load a bitmap from disk, reading X bytes, and then write it back, using Y bytes, and X and Y could be different.

In practice, implementations can ensure isomorphism by, for example, always serializing bitmaps without run containers with the SERIAL_COOKIE_NO_RUNCONTAINER cookie. Yet if you load serialized bitmaps from another source, you should pay attention.

## Testing

At a minimum, all Roaring implementations should be able to parse the two files in the ``testdata`` directory, see the associated README.md file found in the directory.

## Reference implementations

- C/C++: https://github.com/RoaringBitmap/CRoaring
- Java: https://github.com/RoaringBitmap/RoaringBitmap
- Go: https://github.com/RoaringBitmap/roaring
- Rust: https://github.com/RoaringBitmap/roaring-rs
- JavaScript: https://github.com/RoaringBitmap/jsroaring


## Sample Java source code

```Java

    int startOffset = 0;
    boolean hasrun = hasRunContainer();
    if (hasrun) {
      out.writeInt(Integer.reverseBytes(SERIAL_COOKIE | ((size - 1) << 16)));
      byte[] bitmapOfRunContainers = new byte[(size + 7) / 8];
      for (int i = 0; i < size; ++i) {
        if (this.values[i] instanceof RunContainer) {
          bitmapOfRunContainers[i / 8] |= (1 << (i % 8));
        }
      }
      out.write(bitmapOfRunContainers);
      if (this.size < NO_OFFSET_THRESHOLD) {
        startOffset = 4 + 4 * this.size + bitmapOfRunContainers.length;
      } else {
        startOffset = 4 + 8 * this.size + bitmapOfRunContainers.length;
      }
    } else { // backwards compatibility
      out.writeInt(Integer.reverseBytes(SERIAL_COOKIE_NO_RUNCONTAINER));
      out.writeInt(Integer.reverseBytes(size));
      startOffset = 4 + 4 + 4 * this.size + 4 * this.size;
    }
    for (int k = 0; k < size; ++k) {
      out.writeShort(Short.reverseBytes(this.keys[k]));
      out.writeShort(Short.reverseBytes((short) (this.values[k].getCardinality() - 1)));
    }
    if ((!hasrun) || (this.size >= NO_OFFSET_THRESHOLD)) {
      // writing the containers offsets
      for (int k = 0; k < this.size; k++) {
        out.writeInt(Integer.reverseBytes(startOffset));
        startOffset = startOffset + this.values[k].getArraySizeInBytes();
      }
    }
    for (int k = 0; k < size; ++k) {
      values[k].writeArray(out);
    }
```
## Sample C source code
```C

    char *initbuf = buf;
    uint32_t startOffset = 0;
    bool hasrun = ra_has_run_container(ra);
    if (hasrun) {
        uint32_t cookie = SERIAL_COOKIE | ((ra->size - 1) << 16);
        memcpy(buf, &cookie, sizeof(cookie));
        buf += sizeof(cookie);
        uint32_t s = (ra->size + 7) / 8;
        uint8_t *bitmapOfRunContainers = (uint8_t *)calloc(s, 1);
        assert(bitmapOfRunContainers != NULL);  // todo: handle
        for (int32_t i = 0; i < ra->size; ++i) {
            if (get_container_type(ra->containers[i], ra->typecodes[i]) ==
                RUN_CONTAINER_TYPE_CODE) {
                bitmapOfRunContainers[i / 8] |= (1 << (i % 8));
            }
        }
        memcpy(buf, bitmapOfRunContainers, s);
        buf += s;
        free(bitmapOfRunContainers);
        if (ra->size < NO_OFFSET_THRESHOLD) {
            startOffset = 4 + 4 * ra->size + s;
        } else {
            startOffset = 4 + 8 * ra->size + s;
        }
    } else {  // backwards compatibility
        uint32_t cookie = SERIAL_COOKIE_NO_RUNCONTAINER;

        memcpy(buf, &cookie, sizeof(cookie));
        buf += sizeof(cookie);
        memcpy(buf, &ra->size, sizeof(ra->size));
        buf += sizeof(ra->size);

        startOffset = 4 + 4 + 4 * ra->size + 4 * ra->size;
    }
    for (int32_t k = 0; k < ra->size; ++k) {
        memcpy(buf, &ra->keys[k], sizeof(ra->keys[k]));
        buf += sizeof(ra->keys[k]);

        uint16_t card =
            container_get_cardinality(ra->containers[k], ra->typecodes[k]) - 1;
        memcpy(buf, &card, sizeof(card));
        buf += sizeof(card);
    }
    if ((!hasrun) || (ra->size >= NO_OFFSET_THRESHOLD)) {
        // writing the containers offsets
        for (int32_t k = 0; k < ra->size; k++) {
            memcpy(buf, &startOffset, sizeof(startOffset));
            buf += sizeof(startOffset);
            startOffset =
                startOffset +
                container_size_in_bytes(ra->containers[k], ra->typecodes[k]);
        }
    }
    for (int32_t k = 0; k < ra->size; ++k) {
        buf += container_write(ra->containers[k], ra->typecodes[k], buf);
    }
```

## Unsigned integers in Java

Java lacks native unsigned integers, but integers are still considered to be unsigned within Roaring, and ordered  according to  ``Integer.compareUnsigned``. 

For 32-bit integers in [0,2147483647], the unsigned and signed integers are indistinguishable since Java relies on a 32-bit two's complement format for its ``int`` type.

# Extension for 64-bit implementations

Some Roaring bitmap implementations may offer a 64-bit implementation. This section proposes a portable format, compatible with some (but not all) 
64-bit implementations. This format is naturally compatible with implementations based on a conventional red-black-tree (as the serialization format 
is similar to the in-memory layout). The keys would be 32-bit integers representing the most significant 32 bits of elements whereas the values of the 
tree are 32-bit Roaring bitmaps. The 32-bit Roaring bitmaps represent the least significant bits of a set of elements.

## General layout

All words are written using little endian encoding.

- Write as long/uint64 the number of buckets (restricted to integers in [0,4294967295]), that is, the number of distinct keys, a key being the most significant 32 bits of an element. Since the count fits in 32 bits, the four most significant bytes are zero. In theory, it might be possible to have 4294967296 buckets but it is currently forbidden by the format. Such a bitmap would use an enormous amount of memory and would be impractical.
- Iterate through buckets ordered by increasing keys (as unsigned integers), for each:
  - first write as int/uint32 the key, that is, the most significant 32 bits of the elements in the bucket (in [0,2^32-1]);
  - second write the 32-bit Roaring bitmap (using the standard format above) representing the least significant 32 bits of the elements in the bucket.

![Layout of the portable 64-bit format](figures/layout64.svg)

## Unsigned longs in Java

Java lacks native unsigned longs, but longs are still considered to be unsigned within Roaring, and ordered according to ``Long.compareUnsigned``. 

For 64-bit integers in [0,9223372036854775807], the unsigned and signed longs are indistinguishable since Java relies on a 64-bit two's complement format for its ``long`` type.

## Alternative 64-bit implementations

Java Roaring bitmaps implementation offers an [ART-based 64-bit implementation](https://github.com/RoaringBitmap/RoaringBitmap/blob/master/RoaringBitmap/src/main/java/org/roaringbitmap/longlong/Roaring64Bitmap.java).
It may reach better performances (compression and/or computation). But as of 2022-11, it is not compatible with this Serialization format. 

Java Roaring bitmaps implementation offers an [``Map``-based 64-bit implementation](https://github.com/RoaringBitmap/RoaringBitmap/blob/master/RoaringBitmap/src/main/java/org/roaringbitmap/longlong/Roaring64NavigableMap.java) handling signed longs.
It is not compatible with this serialization format (which does not handle signed keys).

# Kaitai Struct Definitions

See [roaringbitmap.ksy](roaringbitmap.ksy) and [roaringbitmap64.ksy](roaringbitmap64.ksy) for the [Kaitai Struct]
definitions of the Roaring bitmap format for 32-bit and 64-bit implementations respectively. (Offered on a best effort basis at this time.)

We recommend testing your data files and our Kaitai struct definitions in the
[Kaitai Web IDE](https://ide.kaitai.io/).

[Kaitai Struct]: https://kaitai.io/
