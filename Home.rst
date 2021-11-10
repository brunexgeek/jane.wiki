Jane is a `TypeScript <https://www.typescriptlang.org>`_-based programming language that translates to C99, allowing you to generate a native executable/library. Since it produces C source code, you can run Jane programs on almost any platform that has a C99-compatible compiler, such as GNU/Linux, Windows and even a web browser (via WebAssembly).

Jane has many similarities to TypeScript, particularly in syntax, but there are some important differences you have to consider when implementing in Jane. For a list of differences between the two languages, see section `Differences from TypeScript <https://github.com/brunexgeek/jane/wiki/Home#differences-from-typescript>`.

Differences from TypeScript
---------------------------

The following table contains a non-exhaustive list of differences between TypeScript and Jane.

.. list-table::
    :widths: 15 10 30
    :header-rows: 1

    * - Aspect
      - TypeScript
      - Jane

    * - Programming model/style
      - prototype-based
      - class-based

    * - Type checking
      - Optional
      - Always performed

    * - Primitive types
      - `boolean`, `string`, `number`, `arrays`, `any`, `bigint` and `symbol`
      - remove `any`, `bigint` and `symbol`; add new types

    * - Absent or uninitialized value
      - `null` or `undefined` (behavior depends on `strictNullCheks` option)
      - `null` (all non-primitive are nullable)

Also, the following features/idioms are not supported by Jane. Some of it may be supported in the future.

- Object types
- Type aliases
- Anonymous functions
- Arrow functions
- Union types
- Literal types
- Generic classes
- Class expressions

Primitive types
---------------

.. list-table::
   :widths: 15 10 30
   :header-rows: 1

   * - Type
     - Bits
     - C99 equivalent
   * - byte
     - 8
     - int8_t
   * - short
     - 16
     - int16_t
   * - int
     - 32
     - int32_t
   * - long
     - 64
     - int64_t
   * - ubyte
     - 8
     - uint8_t
   * - ushort
     - 16
     - uint16_t
   * - uint
     - 32
     - uint32_t
   * - ulong
     - 64
     - uint64_t
   * - char
     - 16
     - uint16_t
   * - boolean
     - 8
     - uint8_t
   * - string
     - n/a
     - const char *

