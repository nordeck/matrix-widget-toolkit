# @matrix-widget-toolkit/events

## 1.1.0

### Minor Changes

- 83bdb73: Add `getRoomMemberDisplayNames` to calculate the display names of all room members in a single pass. Calling `getRoomMemberDisplayName` for every member compares every member with every other member, which is slow in large rooms.

### Patch Changes

- 5e31e07: Remove default values from the power levels validation schema. They were never applied because only the validation result is used.

## 1.0.1

### Patch Changes

- 3864484: Update `joi` to v18 and remove the export of the `createEvent`, `powerLevelsEvent`, `roomEvent,stateEvent` and `toDeviceMessage` schemas

## 1.0.0

### Major Changes

- 3d417f9: Add package with Matrix event types, validators, and power level helpers so they can be used without widget dependencies.
