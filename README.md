<!--

@license Apache-2.0

Copyright (c) 2026 The Stdlib Authors.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

   http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.

-->


<details>
  <summary>
    About stdlib...
  </summary>
  <p>We believe in a future in which the web is a preferred environment for numerical computation. To help realize this future, we've built stdlib. stdlib is a standard library, with an emphasis on numerical and scientific computation, written in JavaScript (and C) for execution in browsers and in Node.js.</p>
  <p>The library is fully decomposable, being architected in such a way that you can swap out and mix and match APIs and functionality to cater to your exact preferences and use cases.</p>
  <p>When you use stdlib, you can be absolutely certain that you are using the most thorough, rigorous, well-written, studied, documented, tested, measured, and high-quality code out there.</p>
  <p>To join us in bringing numerical computing to the web, get started by checking us out on <a href="https://github.com/stdlib-js/stdlib">GitHub</a>, and please consider <a href="https://opencollective.com/stdlib">financially supporting stdlib</a>. We greatly appreciate your continued support!</p>
</details>

# shallowCopy

[![NPM version][npm-image]][npm-url] [![Build Status][test-image]][test-url] [![Coverage Status][coverage-image]][coverage-url] <!-- [![dependencies][dependencies-image]][dependencies-url] -->

> Return a shallow copy of a JSON document.

<!-- Package usage documentation. -->

<section class="installation">

## Installation

```bash
npm install @stdlib/utils-json-patch-base-shallow-copy
```

Alternatively,

-   To load the package in a website via a `script` tag without installation and bundlers, use the [ES Module][es-module] available on the [`esm`][esm-url] branch (see [README][esm-readme]).
-   If you are using Deno, visit the [`deno`][deno-url] branch (see [README][deno-readme] for usage intructions).
-   For use in Observable, or in browser/node environments, use the [Universal Module Definition (UMD)][umd] build available on the [`umd`][umd-url] branch (see [README][umd-readme]).

The [branches.md][branches-url] file summarizes the available branches and displays a diagram illustrating their relationships.

To view installation and usage instructions specific to each branch build, be sure to explicitly navigate to the respective README files on each branch, as linked to above.

</section>

<section class="usage">

## Usage

```javascript
var shallowCopy = require( '@stdlib/utils-json-patch-base-shallow-copy' );
```

#### shallowCopy( value )

Returns a shallow copy of a JSON document.

```javascript
var doc = {
    'a': 1,
    'b': {
        'c': 2
    }
};
var out = shallowCopy( doc );
// returns { 'a': 1, 'b': { 'c': 2 } }

var bool = ( out === doc );
// returns false

bool = ( out.b === doc.b );
// returns true
```

The function also supports arrays.

```javascript
var doc = [ 1, [ 2, 3 ] ];
var out = shallowCopy( doc );
// returns [ 1, [ 2, 3 ] ]

var bool = ( out[ 1 ] === doc[ 1 ] );
// returns true
```

The function returns a mutable copy of a frozen document.

<!-- TODO: update with `object/freeze` and `assert/is-frozen-object` once added -->

```javascript
var doc = Object.freeze( [ 1, 2, 3 ] );

var out = shallowCopy( doc );
// returns [ 1, 2, 3 ]

out.push( 4 );

var bool = Object.isFrozen( out );
// returns false
```

</section>

<!-- /.usage -->

<!-- Package usage notes. Make sure to keep an empty line after the `section` element and another before the `/section` close. -->

<section class="notes">

## Notes

-   The returned copy is always mutable (i.e., it is neither frozen nor sealed, even if `value` is).
-   An own `__proto__` property is copied as an own property, and, thus, does not change the prototype of the returned copy.

</section>

<!-- /.notes -->

<!-- Package usage examples. -->

<section class="examples">

## Examples

<!-- eslint no-undef: "error" -->

```javascript
var objectKeys = require( '@stdlib/utils-keys' );
var parseJSON = require( '@stdlib/utils-parse-json' );
var shallowCopy = require( '@stdlib/utils-json-patch-base-shallow-copy' );

// Copy an object:
var doc = {
    'a': 1,
    'b': {
        'c': 2
    }
};
var out = shallowCopy( doc );

out.a = 3;
console.log( out );
// => { 'a': 3, 'b': { 'c': 2 } }

console.log( doc );
// => { 'a': 1, 'b': { 'c': 2 } }

console.log( out.b === doc.b );
// => true

// Copy an object having an own `__proto__` property:
doc = parseJSON( '{"__proto__":{"polluted":true},"a":1}' );
out = shallowCopy( doc );

console.log( objectKeys( out ) );
// => [ '__proto__', 'a' ]

console.log( out.polluted );
// => undefined
```

</section>

<!-- /.examples -->

<!-- Section for related `stdlib` packages. Do not manually edit this section, as it is automatically populated. -->

<section class="related">

</section>

<!-- /.related -->

<!-- Section for all links. Make sure to keep an empty line after the `section` element and another before the `/section` close. -->


<section class="main-repo" >

* * *

## Notice

This package is part of [stdlib][stdlib], a standard library for JavaScript and Node.js, with an emphasis on numerical and scientific computing. The library provides a collection of robust, high performance libraries for mathematics, statistics, streams, utilities, and more.

For more information on the project, filing bug reports and feature requests, and guidance on how to develop [stdlib][stdlib], see the main project [repository][stdlib].

#### Community

[![Chat][chat-image]][chat-url]

---

## License

See [LICENSE][stdlib-license].


## Copyright

Copyright &copy; 2016-2026. The Stdlib [Authors][stdlib-authors].

</section>

<!-- /.stdlib -->

<!-- Section for all links. Make sure to keep an empty line after the `section` element and another before the `/section` close. -->

<section class="links">

[npm-image]: http://img.shields.io/npm/v/@stdlib/utils-json-patch-base-shallow-copy.svg
[npm-url]: https://npmjs.org/package/@stdlib/utils-json-patch-base-shallow-copy

[test-image]: https://github.com/stdlib-js/utils-json-patch-base-shallow-copy/actions/workflows/test.yml/badge.svg?branch=main
[test-url]: https://github.com/stdlib-js/utils-json-patch-base-shallow-copy/actions/workflows/test.yml?query=branch:main

[coverage-image]: https://img.shields.io/codecov/c/github/stdlib-js/utils-json-patch-base-shallow-copy/main.svg
[coverage-url]: https://codecov.io/github/stdlib-js/utils-json-patch-base-shallow-copy?branch=main

<!--

[dependencies-image]: https://img.shields.io/david/stdlib-js/utils-json-patch-base-shallow-copy.svg
[dependencies-url]: https://david-dm.org/stdlib-js/utils-json-patch-base-shallow-copy/main

-->

[chat-image]: https://img.shields.io/badge/zulip-join_chat-brightgreen.svg
[chat-url]: https://stdlib.zulipchat.com

[stdlib]: https://github.com/stdlib-js/stdlib

[stdlib-authors]: https://github.com/stdlib-js/stdlib/graphs/contributors

[umd]: https://github.com/umdjs/umd
[es-module]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules

[deno-url]: https://github.com/stdlib-js/utils-json-patch-base-shallow-copy/tree/deno
[deno-readme]: https://github.com/stdlib-js/utils-json-patch-base-shallow-copy/blob/deno/README.md
[umd-url]: https://github.com/stdlib-js/utils-json-patch-base-shallow-copy/tree/umd
[umd-readme]: https://github.com/stdlib-js/utils-json-patch-base-shallow-copy/blob/umd/README.md
[esm-url]: https://github.com/stdlib-js/utils-json-patch-base-shallow-copy/tree/esm
[esm-readme]: https://github.com/stdlib-js/utils-json-patch-base-shallow-copy/blob/esm/README.md
[branches-url]: https://github.com/stdlib-js/utils-json-patch-base-shallow-copy/blob/main/branches.md

[stdlib-license]: https://raw.githubusercontent.com/stdlib-js/utils-json-patch-base-shallow-copy/main/LICENSE

</section>

<!-- /.links -->
