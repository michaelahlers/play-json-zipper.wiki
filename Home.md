# JsZipper

Play JSON advanced (and monadic) manipulations. Per the original author's notes, _it should be considered experimental._

## Status

| | [**Play JSON 2.3**](https://playframework.com/documentation/2.3.x/ScalaJson) | [**Play JSON 2.4**](https://playframework.com/documentation/2.4.x/ScalaJson) | [**Play JSON 2.5**](https://playframework.com/documentation/2.5.x/ScalaJson) |
| --- | --- | --- | --- |
| CI | [![Build Status](https://travis-ci.org/michaelahlers/play-json-zipper.svg?branch=v1.2.0.23)](https://travis-ci.org/michaelahlers/play-json-zipper) | _Pending_ | _Pending_ |

## Installing

### SBT

If not already present, add Ahlers Consulting's repository to your resolvers:

```scala
resolvers +=
  "Ahlers Consulting" at "http://michaelahlers-public.s3-website-us-east-1.amazonaws.com/Artifacts"
```

Then append the appropriate dependency, depending on which version of Play JSON your project uses.

#### Play JSON 2.3.x

Release:

```scala
libraryDependencies +=
  "consulting.ahlers" %% "play-json-zipper" % "1.2.0.23.2"
```

Or snapshot:

```scala
libraryDependencies +=
  "consulting.ahlers" %% "play-json-zipper" % "1.2.0.23.3-SNAPSHOT"
```

#### Play JSON 2.4.x

_Coming soon._

<!--
```scala
libraryDependencies +=
  "com.github.michaelahlers" %% "play-json-zipper" % "1.2.0.24.0-SNAPSHOT"
```
-->

#### Play JSON 2.5.x

_Coming soon._

<!--
```scala
libraryDependencies +=
  "com.github.michaelahlers" %% "play-json-zipper" % "1.2.0.25.0-SNAPSHOT"
```
-->

## Description

JsZipper is a new tool allowing much more complex and powerful manipulations of JSON structures for Play JSON API. This libary is inspired by the [Zipper](http://en.wikipedia.org/wiki/Zipper_\(data_structure\)) concept introduced by [Gérard Huet](http://en.wikipedia.org/wiki/Gérard_Huet) in 1997.

The Zipper allows to update immutable traversable structures in an efficient way. JSON is an immutable AST so it fits well.

A Zipper behaves like a loupe that walks through each node of the AST (left/right/up/down) while keeping aware of the nodes on its left, its right and its upper. The interesting idea behind the loupe is that when it targets a node, it can modify and even delete the focused node. The analogy to the pants zipper is quite good too because when it goes down the tree, it behaves as if it was <i>opening</i> the tree to be able to drive the loupe through all nodes and when it goes up, it <i>closes</i> back the tree... I won't tell more here, it would be too long.

JsZipper is a specific interpretation of Zipper concept for Play JSON API based on:

- Scala Streams to lazily go through / update / construct a JSON AST
- Monadic aspects to provide _funnier_ ways of manipulating a JSON AST (see below)

_Please note, JsZipper is not an end in itself but a tool useful to provide new API to manipulate JSON._

## Rationales

### Fork

This project is forked from [Pascal Voitot's excellent JsZipper project](https://github.com/mandubian/play-json-zipper) for the purposes of maintaining currency against all modern versions of Play JSON and updated release artifacts in public repositories. Apart from specific project style nits, it seeks to make little or no modifications to upstream sources—except in cases where it's necessary for compatibility with different Play JSON versions.

### Branching

There seems no single best practice for what this project aims to achieve. Any given release tracks against a specific upstream release, including—when necessary—modifications to accommodate changes in a dependency. Those changes must also be versioned.

Branches are named to encode the upstream version _and_ Play JSON version. Following closely [Semantic Version](http://semver.org/) convensions, it uses only digits. The least significant digit of this scheme is excluded, and made part of tagged releases only.

In concrete terms, names are, where _a_, _b_, and _c_ are the upstream's major, minor, and patch numbers, while _x_ designates _this project's version_, as follows:

| Upstream | Play JSON 2.3 | Play JSON 2.4 | Play JSON 2.5 |
| --- | --- | --- | --- |
| _a_._b_._c_ | v*a*._b_._c_.23._x_ | v*a*._b_._c_.24._x_ | v*a*._b_._c_.25._x_ |

As of this writing, upstream is maintained against Play JSON 2.3, and so the v*a*._b_._c_.23._x_ will receives patches which are then merged to its siblings. If that changes—say to 2.4—the v*a*._b_._c_.24._x_ will receive patches to be shared in similar fashion.

For this reason, there is no sensible state for `master`, and it has been removed—replaced with the branch tracking upstream changes.