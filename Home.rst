Jane is a `TypeScript <https://www.typescriptlang.org>`_-based programming language that translates to C99, allowing you to generate a native executable/library. Since it produces C source code, you can run Jane programs on almost any platform that has a C99-compatible compiler, such as GNU/Linux, Windows and even a web browser (via WebAssembly).

Jane has many similarities to TypeScript, particularly in syntax, but there are some important differences you have to consider when implementing in Jane. For a list of differences between the two languages, see section `Differences from TypeScript <https://github.com/brunexgeek/jane/wiki#differences-from-typescript>`_.

The compilation pipeline is divided into three stages:

- **Front-end**: process the input source code and generate an AST;
- **Middle-end**: perform AST optimizations and type checking;
- **Back-end**: generate the ANSI C89 source code.

Differences from TypeScript
---------------------------

The following table contains a non-exhaustive list of differences between TypeScript and Jane.

.. list-table::
    :widths: 20 40 40
    :header-rows: 1

    * - Aspect
      - TypeScript
      - Jane

    * - Programming model/style
      - `prototype-based <https://en.wikipedia.org/wiki/Prototype-based_programming>`_
      - `class-based <https://en.wikipedia.org/wiki/Class-based_programming>`_

    * - Type checking
      - Optional
      - Required

    * - Primitive types
      - `boolean`, `string`, `number`, `any`, `bigint` and `symbol`
      - remove `any`, `bigint` and `symbol`; add new types

    * - Absent or uninitialized value
      - `null` or `undefined` (behavior depends on `strictNullCheks` option)
      - `null`

Also, the following features/idioms are **not** currently supported by Jane. Some of it may be supported in the future.

- `Object types <https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#object-types>`_
- Anonymous functions
- `Type aliases <https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#type-aliases>`_
- Arrow functions
- `Union types <https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#union-types>`_
- `Literal types <https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#literal-types>`_
- Generics
- `Class expressions <https://www.typescriptlang.org/docs/handbook/2/classes.html#class-expressions>`_

Progress
--------

.. list-table::
   :widths: 20 10 35 35
   :header-rows: 1

   *    - Description
        - Front-end
        - Middle-end
        - Back-end
   *    - Global variable
        -
        -
        -
   *    - Function
        -
        -
        -
   *    - Class property
        -
        -
        -
   *    - Class method, constructor and acessor
        -
        -
        -
   *    - Class inheritance
        -
        -
        -
   *    - Interface
        -
        -
        -
   *    - Expressions
        -
        -
        -
   *    - Template string
        -
        -
        -
   *    - ``for...in`` loop
        -
        -
        -
   *    - ``for...of`` loop
        -
        -
        -
   *    - ``for`` loop
        -
        -
        -
   *    - ``while`` loop
        -
        -
        -
   *    - ``do...while`` loop
        -
        -
        -
   *    - ``switch``
        -
        -
        -
   *    - Generics
        -
        -
        -
   *    - ``if`` statement
        -
        -
        -


Primitive types
---------------

Jane inherits some of the TypeScript primitive types and introduces new ones. All primitive types are immutable and `string` is also nullable.

- Logical

  - `boolean`

- Textual

  - `string`

  - `char`

- Integer number

  - `byte`

  - `short`

  - `int`

  - `long`

  - `ubyte`

  - `ushort`

  - `uint`

  - `ulong`

- Floating-point number

  - `float`

  - `double` (or `number`)

The following table give details the types.

.. list-table::
   :widths: 20 10 35 35
   :header-rows: 1

   * - Type
     - Bits
     - Max. value
     - Min. value
   * - byte
     - 8
     - -128
     - +127
   * - short
     - 16
     - -32,768
     - +32,767
   * - int
     - 32
     - -2,147,483,648
     - +2,147,483,647
   * - long
     - 64
     - -9,223,372,036,854,775,808
     - +9,223,372,036,854,775,807
   * - ubyte
     - 8
     - 0
     - 255
   * - ushort
     - 16
     - 0
     - 65535
   * - uint
     - 32
     - 0
     - 4,294,967,295
   * - ulong
     - 64
     - 0
     - 18,446,744,073,709,551,615
   * - char
     - 32
     - 0
     - 4,294,967,295
   * - float
     - 32
     - 0
     - 4,294,967,295
   * - double (or number)
     - 64
     - 0
     - 4,294,967,295

