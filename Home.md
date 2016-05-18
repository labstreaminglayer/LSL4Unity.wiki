# Welcome to the LSL4Unity wiki!

LabStreamingLayer is a data acquisition and synchronization framework for distributed systems with focus on reliability, near-realtime access and time-synchronization. Developed and maintained by Christian A. Kothe at Swartz Center for Computational Neuroscience, University of California San Diego, it's primarily used for scientific experiments in the domain of eeg-based neuroscience and brain-computer-interface research.

For Details on LSL please see the [Google code page](https://code.google.com/p/labstreaminglayer/) or the excellent introduction on Youtube. [Youtube](https://www.youtube.com/watch?v=Y1at7yrcFW0)

# Getting Started

To use the Marker Stream just attach the [LSLMarkerStream script](https://github.com/xfleckx/LSL4Unity/blob/master/Scripts/LSLMarkerStream.cs) to a GameObject and use it from one of your scripts.

```cs
public class ElementWritingMarker: MonoBehaviour
{
    private LSLMarkerStream marker;

    void Start()
    {
        renderer = GetComponent<MeshRenderer>();

        marker = FindObjectOfType<LSLMarkerStream>();
    }

    public void OnCollisionEnter(Collision collision)
    {
        marker.Write("Collision on " + this.name); 
    }
}
```