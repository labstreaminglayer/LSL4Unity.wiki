## Grouping Markers with one timestamp

`double thisMoment = liblsl.local_Clock();` provides a time stamp from a high precision clock. Use this to write multiple marker within the same moment in your code.

## Postpone marker to the end of a rendering frame

An example snipptit from the [LSLMarkerStream script.](https://github.com/xfleckx/LSL4Unity/blob/master/Scripts/LSLMarkerStream.cs#L48)

```cs
    public void WriteBeforeFrameIsDisplayed(string marker)
    {
        pendingMarker = marker;
        StartCoroutine(WriteMarkerAfterImageIsRendered());
    }

    IEnumerator WriteMarkerAfterImageIsRendered()
    {
        yield return new WaitForEndOfFrame();

        Write(pendingMarker);

        yield return null;
    }
```