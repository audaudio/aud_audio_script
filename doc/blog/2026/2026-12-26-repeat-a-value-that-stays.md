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
- Not every script wants that: one that sends all notes off once would end every
  note for ever, and a controller the user moves would jump back. So it is a setting

## Implementation

- The parameter `repeat` says after how many seconds a value that has not changed is
  sent again. It is 0 by default, and nothing changes then
- Values that began together are spread over one more period, so it takes up to twice
  as long
- An instrument that knows the value hears nothing: it is the same
- The overrides of the core and the graph in `pubspec.yaml` are gone. They held the
  tests at versions this package does not support any more

## Result

- A native test pins the blocks in which eight values come again

## Open Points

- Until the first repeat a new node plays with the values it begins with
