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

<img src="assets/workflow.gif" alt="Add a video, choose 2× or 4×, compare and export your MP4" width="100%">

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

The original runs at 23.98 fps. Interflow Quality and Interflow Fast run at 47.95 fps. All excerpts play at **50% speed** and are downsized for GitHub.

### Fast close-up with fine edges

![Fast close-up with fine edges at half speed](assets/comparison-close-up.gif)

<details>
<summary>Foreground sweep across the frame</summary>

![Foreground sweep across the frame at half speed](assets/comparison-sweep.gif)

</details>

<details>
<summary>Fast kick and body rotation</summary>

![Fast kick and body rotation at half speed](assets/comparison-fight.gif)

</details>

<details>
<summary>Close-up during a scene transition</summary>

![Close-up during a scene transition at half speed](assets/comparison-transition.gif)

</details>

<details>
<summary>Rapid camera motion</summary>

![Rapid camera motion at half speed](assets/comparison-camera.gif)

</details>

<details>
<summary>Original, Interflow Quality, and Interflow Fast</summary>

![Original, Interflow Quality, and Interflow Fast at half speed](assets/comparison-three-way.gif)

</details>

## Benchmark

<img src="assets/benchmark.gif" alt="Interflow Fast mode processed 1,594 source frames at 1080p and 2× in 6 minutes 14 seconds" width="100%">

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
