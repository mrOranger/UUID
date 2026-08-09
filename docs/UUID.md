# UUID

This document contains general information and notes about UUID, its working mechanism and historical concepts. UUID
stands for Universally Unique Identifier (also known as GUID = Globally Unique Identifier), and represents a 128-bit 
long hexadecimal characters, grouped in 16 octects.

UUID has been gained popularity in its usage for distributed systems and database primary key. In fact, using an
incremental integer as primary keys, requires coordination between multiple generators for a distributed database. 

However, many implementations of UUID have been delivered to solve design problems. In fact, considering the first
version of UUID, its definition was based on MAC address of the hosting machine, then using the MAC address is not a 
security best practice.

## Format

UUIDs may be represented in binary or decimal format. However, in common applications, it is represented using the
hex-and-dash format, a string consisting of multiple groups in uppercase or lowercase hexadecimal characters, separated
by a `-` symbol. In databases, this is the commonest format used to represent primary keys.

The hex-and-dash representation defines an UUID in the following way:

- 4 octects of hexadecimal characters.
- 2 octects of hexadecimal characters.
- 2 octects of hexadecimal characters.
- 2 octects of hexadecimal characters.
- 6 octects of hexadecimal characters.

The following string in an example of this representation: `463db259-14a4-4f9a-b66a-fad013fe7618`.

Some parts of an UUID are fixed, and represents the specification used for the creation of the code, and the actual
version of the code itself. These two fields are known as: **version** field and **variant** field.

- The version field corresponds to the four most significant bits of the sixth octect.
- The variant field corresponds to the two most significant bits of the eighth octet.

For example, an UUID version 4, created using the RFC9562 specification, is the following:

```
0  1  2  3    4  5    6  7    8  9    10 11 12 13 14 15
7c c3 8a f1 - 4e 2d - 49 6a - b3 1c - 88 0e 5a 77 9d 42
```

- The four most significant bits of octect six, indicates the version of UUID code. Since four most significant bits
  corresponds, exactly, to the first character of the hexadecimal sequence `49`. The version of the following UUID is
  the fourth.

- Moreover, the two most significant bits of the octect eight indicates the variant of the UUID. In our example,
  only characters `8`, `9`, `a` or `b` indicates the variant RFC9562.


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
