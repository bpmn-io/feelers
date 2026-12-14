# Changelog

All notable changes to [feelers](https://github.com/bpmn-io/feelers/tree/main/packages/feelers) are documented here. We use [semantic versioning](http://semver.org/) for releases.

## Unreleased

___Note:__ Yet to be released changes appear here._

## 3.3.0

* `DEPS`: update to `@bpmn-io/feelin@7.2.0`

## 3.2.0

* `DEPS`: update to `@bpmn-io/feelin@7`

## 3.1.0

* `FEAT`: expose used parse utilities ([#114](https://github.com/bpmn-io/feelers/pull/114))

## 3.0.0

_Trims down to only offer only core interpreter._

* `CHORE`: drop grammar exports ([#113](https://github.com/bpmn-io/feelers/pull/113))
* `CHORE`: drop editor exports ([#113](https://github.com/bpmn-io/feelers/pull/113))

### Breaking Changes

* Other features (editor, grammar) moved to dedicated packages ([#113](https://github.com/bpmn-io/feelers/pull/113))

## 2.1.1

* `FIX`: correct editor types
* `FIX`: correct lint types
* `FIX`: correct types to allow embedding into any host language ([#112](https://github.com/bpmn-io/feelers/pull/112))

## 2.1.0

* `FEAT`: export type definitions ([#111](https://github.com/bpmn-io/feelers/pull/111))

## 2.0.0

* `FEAT`: turn into event emitter ([#107](https://github.com/bpmn-io/feelers/pull/107))
* `FEAT`: expose modules via dedicated sub-paths (`lang`, `parser`, `interpreter`, `editor`) ([#108](https://github.com/bpmn-io/feelers/pull/108))
* `CHORE`: turn into ES module ([#108](https://github.com/bpmn-io/feelers/pull/108))
* `CHORE`: drop bundling ([#108](https://github.com/bpmn-io/feelers/pull/108))
* `CHORE`: some typing improvements

### Breaking change

* This library is now an ES module and requires `Node >= 20.12` or compatible browser environments to consume.
* The library is no longer bundled

## 1.5.1

_Correct distribution._

## 1.5.0

* `DEPS`: update to `@bpmn-io/feel-lint@3.1.0`
* `DEPS`: use `@bpmn-io/lezer-feel@2.1.0`
* `DEPS`: use `@bpmn-io/feelin@6.1.0`
* `DEPS`: update to `min-dom@5.2.0`
* `DEPS`: update `codemirror/*` dependencies
* `DEPS`: update `lezer/*` dependencies

## 1.4.0

* `FEAT`: add line wrapping option ([#45](https://github.com/bpmn-io/feelers/issues/45))

## 1.3.1

* `FIX`: allow context overrides for builtins ([aa20cbba](https://github.com/bpmn-io/feelers/commit/aa20cbbadaf101ebbcc596a17accd3f687846770))

## 1.3.0

* `FEAT`: add sanitizer option to feelers ([#27](https://github.com/bpmn-io/feelers/pull/27))
* `DEPS`: update to `feelin@3.0.0`
* `DEPS`: update to `lezer-feel@1.2.4`
* `DEPS`: update to `@bpmn-io/feel-lint@1.2.0`

## 1.2.0

* `FEAT`: evaluate expressions with feel native string conversion ([#6a30a7c8](https://github.com/bpmn-io/feelers/commit/6a30a7c85a21d5215dead7e1d2639d0aea3f79dc))
* `DEPS`: update to `feelin@2.3.0`
* `DEPS`: update to `@bpmn-io/feel-lint@1.1.1`

## 1.1.0

* `DEPS`: update to `@bpmn-io/feel-lint@1.1.0`

## 1.0.0

* `FIX`: expose module using `mjs` extension ([#21](https://github.com/bpmn-io/feelers/pull/21))
* `FIX`: correct playground not bundling ([#21](https://github.com/bpmn-io/feelers/pull/21))
* `DEPS`: update to `lezer-feel@1.2.0`
* `DEPS`: update to `feelin@1.2.0`
* `DEPS`: update `lezer*` dependencies

## 0.1.0

### Breaking Changes

* `DEPS`: bumped feelin to `1.0.0`, which no longer supports expression list evaluation, as per the DMN FEEL specification. This is unlikely to have affected many people, if any.

## 0.1.0-alpha.8

* `FEAT`: added single line mode

## 0.1.0-alpha.6

* `FEAT`: higher contrast light theme

## 0.1.0-alpha.5

* `FEAT`: parameterized the editor host language (markdown is now opt-in)
* `FIX`: adjusted themes to match variable and bracket color

## 0.1.0-alpha.4

* `FEAT`: added content attribute extension to API

## 0.1.0-alpha.3

* `FIX`: differentiated cursor from bracket match outlines in light mode

## 0.1.0-alpha.2

* `FEAT`: implemented light mode

## 0.1.0-alpha.1

* `FIX`: fixed exports

## 0.1.0-alpha.0

_Initial release._
