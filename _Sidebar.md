# Overview

* [[Quickstart]]

# Concepts

* [[Mocks]]
* [[Setups]]
* [[Matchers]]
* [[Verification]]

# API Reference

## Classes

* [`Mock`](Mock-class)
* [`Mock<T>`](Mock\<T\>-class)
* [`Mocks`](Mocks-class)
* [`MockSequence`](MockSequence-class)
* [`MockRepository<T>`](MockRepository-T-class)

## Methods

### Static factory methods:

* [`Mock.Of`](Mock-Of-method)
* [`Mocks.Of`](Mocks-Of-method)

### Methods on a mock:

* [_`mock`_`.Setup`](mock-Setup-verb)
* [_`mock`_`.SetupGet`](mock-SetupGet-verb)
* [_`mock`_`.SetupSequence`](mock-SetupSequence-veb)
* [_`mock`_`.SetupSet`](mock-SetupSet-verb)
* [_`mock`_`.Verifiable`](mock-Verifiable-verb)
* [_`mock`_`.Verify`](mock-Verify-verb)
* [_`mock`_`.VerifyAll`](mock-VerifyAll-verb)

### Methods on a setup:

* [_`setup`_`.Callback`](setup-Callback-verb)
* [_`setup`_`.CallbackAsync`](setup-CallbackAsync-verb)
* [_`setup`_`.Raises`](setup-Raises-verb)
* [_`setup`_`.Returns`](setup-Returns-verb)
* [_`setup`_`.ReturnsAsync`](setup-ReturnsAsync-verb)
* [_`setup`_`.Throws`](setup-Throws-verb)
* [_`setup`_`.ThrowsAsync`](setup-ThrowsAsync-verb)