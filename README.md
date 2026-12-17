<div align="center">

<img src="assets/hero.png" alt="Interflow Studio — More frames. Smoother motion." width="100%">

**Video frame interpolation for Windows and Google Colab**

[Get started](#get-started) · [Workflow](#workflow) · [Technology](#technology) · [Comparison](#comparison) · [Benchmark](#benchmark) · [Support](#support)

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

## Comparison

![Side-by-side comparison of the original 23.98 fps clip and the Interflow Fast 47.95 fps export](assets/comparison.gif)

Original footage (23.98 fps) on the left and the Interflow Fast export (47.95 fps) on the right. The same excerpt is shown at half speed and downsized for GitHub.

## Benchmark

<img src="assets/benchmark.png" alt="Interflow Fast mode processed 1,594 source frames at 1080p and 2× in 6 minutes 14 seconds" width="100%">

| Fast mode · 1080p · 2× | Result |
| --- | ---: |
| Source frames | 1,594 |
| Processing time | **6m 14s** |
| Inference and transfers | 343.04 s |
| Settled batch size | 8 |
| Average GPU utilization | 82% |

This is a single benchmark run. The processing timer starts after the first processed frame.

## Support

Email [Interflow support](mailto:shantanuranjan8@gmail.com) with the edition you’re using and the exact error message.
