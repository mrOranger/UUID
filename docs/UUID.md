# UUID

This document contains general information and notes about UUID, its working mechanism and historical concepts. UUID
stands for Universally Unique Identifier, and represents a 128-bit long hexadecimal characters, grouped in 16 octects.

UUIDs may be represented in binary or decimal format. However, in common applications, it is represented using the
hex-and-dash format, a string consisting of multiple groups in uppercase or lowercase hexadecimal characters, separated
by a `-` symbol. In databases, this is the commonest format used to represent primary keys.

The hex-and-dash format, is described in [RFC 9561](https://www.rfc-editor.org/rfc/rfc9562.html#name-uuid-format) document,
using the following ABNF (Augmented Backus-Naur Form):

```c
UUID     = 4hexOctet "-"
           2hexOctet "-"
           2hexOctet "-"
           2hexOctet "-"
           6hexOctet
hexOctet = HEXDIG HEXDIG
DIGIT    = %x30-39
HEXDIG   = DIGIT / "A" / "B" / "C" / "D" / "E" / "F"
```

Notice that `DIGIT` is the hexadecimal representation of digits between `0-9` in ASCII code.

This is a real UUID representation, described by the previous ABNF:

```c
f81d4fae-7dec-11d0-a765-00a0c91e6bf6
```

However, this is a familiar and human-readable representation of UUID. Practically, an UUID is just a 126-bit long code.
In fact, in the next session we are going to analyze how an UUID is composed, using a 32-bit based chart.

## Versions

Many versions of UUID have been released during the years:

## Version 1 (UUID v1)

## Version 2 (UUID v2)

## Version 3 (UUID v3)

## Version 4 (UUID v4)

## Version 5 (UUID v5)

## Version 6 (UUID v6)

## Version 7 (UUID v7)

## Version 8 (UUID v8)
