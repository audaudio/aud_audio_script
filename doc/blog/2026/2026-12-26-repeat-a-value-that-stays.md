<!--
@license
Copyright (c) Audanika. All Rights Reserved.

Use of this source code is governed by terms that can be
found in the LICENSE file in the root of this package.
-->

# Repeat a value that stays

## Motivation

- The node sent a value when it changed, and remembered it beyond the next script. A
  node that was connected later never heard of a value that stays, e.g. a gain a script
  returns as a constant. It played 5 dB too loud

## Strategy

- The node cannot know who listens. So it says everything again after a while

## Implementation

- A value that has not changed is sent again after a quarter to half a second. Values
  that began together come again in different blocks, so that no block has many
- An instrument that knows the value hears nothing: it is the same
- The overrides of the core and the graph in `pubspec.yaml` are gone. They held the
  tests at versions this package does not support any more

## Result

- A native test pins the blocks in which eight values come again

## Open Points

- For up to half a second a new node plays with the values it begins with
