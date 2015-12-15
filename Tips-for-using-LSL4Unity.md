## Grouping Markers with one timestamp

`double thisMoment = liblsl.local_Clock();` provides a time stamp from a high precision clock. Use this to write multiple marker within the same moment in your code.