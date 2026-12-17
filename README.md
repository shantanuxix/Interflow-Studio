<div align="center">

<img src="assets/hero.png" alt="Interflow Studio — More frames. Smoother motion." width="100%">

**Video frame interpolation for Windows and Google Colab**

[Get started](#get-started) · [Workflow](#workflow) · [Technology](#technology) · [Benchmark](#benchmark) · [Support](#support)

</div>

## Get started

Interflow generates intermediate frames to smooth motion and exports an MP4. Choose **2×** or **4×** to increase the frame rate while keeping the original playback speed.

| Edition | Setup | Where processing runs |
| --- | --- | --- |
| **Windows** | Download the Windows installer from your Interflow release or purchase page, then open the desktop shortcut. Initial setup requires an internet connection. | On your computer. Footage stays local during conversion. |
| **Google Colab** | Open the supplied notebook, select a GPU runtime, then run **Set up Studio** and **Open Studio**. | On the Colab runtime. Download your MP4 before disconnecting. |

## Workflow

<img src="assets/workflow.png" alt="Add a video, choose 2× or 4×, compare and export your MP4" width="100%">

1. **Add a video.** Studio reads the source dimensions and recommends the closest resolution preset.
2. **Choose a frame rate and mode.** Use 2× or 4× and select a processing mode below.
3. **Inspect and export.** Compare source and result in Studio, then download the MP4. Colab also includes a **Recover a video** cell.

## Technology

Interflow predicts the frames between existing ones. GPU acceleration and adaptive batching help it use the available hardware efficiently.

| Mode | Best for |
| --- | --- |
| **Fast · Everyday** (default) | Quicker renders for everyday clips. Check fast action and transitions before exporting. |
| **Enterprise · Full-frame Quality** | Demanding footage and final delivery. Full-frame attention retains more context and can take longer. |

## Benchmark

<img src="assets/benchmark.png" alt="Detailed Interflow 1080p benchmark with 1,594 source frames and a 9-minute 53-second previous render" width="100%">

| Same 1080p clip · 2× · 1,594 source frames | Previous configuration | Fast configuration |
| --- | ---: | ---: |
| Processing time | 9m 53s | **6m 14s** |
| Inference and transfers | 583.17 s | **343.04 s** |
| Settled batch size | 1 | 8 |

The Fast configuration cut processing time by **37%** in this run. The timer starts after the first processed frame. Batch size and attention settings also changed, so this is a comparison of the two Interflow configurations.

## Support

Email [Interflow support](mailto:shantanuranjan8@gmail.com) with the edition you’re using and the exact error message.
