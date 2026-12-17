<div align="center">



<p align="center"><img src="assets/hero.png" alt="Interflow Studio — More frames. Smoother motion." width="100%"></p>



<p align="center"><strong>Video frame interpolation for Windows and Google Colab</strong></p>



<p align="center"><a href="#get-started">Get started</a> · <a href="#workflow">Workflow</a> · <a href="#technology">Technology</a> · <a href="#comparison">Comparison</a> · <a href="#benchmark">Benchmark</a> · <a href="#support">Support</a></p>



</div>



<a name="get-started"></a>
<h2 align="center">Get started</h2>



<p align="center">Interflow generates intermediate frames to smooth motion and exports an MP4. Choose <strong>2×</strong> or <strong>4×</strong> to increase the frame rate while keeping the original playback speed.</p>



<div align="center"><table>

<tr><th align="center">Edition</th><th align="center">Setup</th><th align="center">Where processing runs</th></tr>

<tr><td align="center"><strong>Windows</strong></td><td align="center">Download the Windows installer from your Interflow release or purchase page, then open the desktop shortcut. Initial setup requires an internet connection.</td><td align="center">On your computer. Footage stays local during conversion.</td></tr>

<tr><td align="center"><strong>Google Colab</strong></td><td align="center">Open the supplied notebook, select a GPU runtime, then run <strong>Set up Studio</strong> and <strong>Open Studio</strong>.</td><td align="center">On the Colab runtime. Download your MP4 before disconnecting.</td></tr>

</table></div>



<a name="workflow"></a>
<h2 align="center">Workflow</h2>



<p align="center"><img src="assets/workflow.gif" alt="Add a video, choose 2× or 4×, compare and export your MP4" width="100%"></p>



<p align="center">1. <strong>Add a video.</strong> Studio reads the source dimensions and recommends the closest resolution preset.</p>

<p align="center">2. <strong>Choose a frame rate and mode.</strong> Use 2× or 4× and select a processing mode below.</p>

<p align="center">3. <strong>Inspect and export.</strong> Compare source and result in Studio, then download the MP4. Colab also includes a <strong>Recover a video</strong> cell.</p>



<a name="technology"></a>
<h2 align="center">Technology</h2>



<p align="center">Interflow predicts the frames between existing ones. GPU acceleration and adaptive batching help it use the available hardware efficiently.</p>



<div align="center"><table>

<tr><th align="center">Mode</th><th align="center">Best for</th></tr>

<tr><td align="center"><strong>Fast · Everyday</strong> (default)</td><td align="center">Quicker renders for everyday clips. Check fast action and transitions before exporting.</td></tr>

<tr><td align="center"><strong>Enterprise · Full-frame Quality</strong></td><td align="center">Demanding footage and final delivery. Full-frame attention retains more context and can take longer.</td></tr>

</table></div>


<a name="comparison"></a>
<h2 align="center">Comparison</h2>



<p align="center">Each panel shows its export frame rate. All excerpts play at <strong>50% speed</strong> and are downsized for GitHub.</p>



<a name="fast-close-up-with-fine-edges"></a>
<h3 align="center">Fast close-up with fine edges</h3>



<p align="center"><img alt="Fast close-up with fine edges at half speed" src="assets/comparison-close-up.gif"></p>



<a name="foreground-sweep-across-the-frame"></a>
<h3 align="center">Foreground sweep across the frame</h3>



<p align="center"><img alt="Foreground sweep across the frame at half speed" src="assets/comparison-sweep.gif"></p>



<a name="fast-kick-and-body-rotation"></a>
<h3 align="center">Fast kick and body rotation</h3>



<p align="center"><img alt="Fast kick and body rotation at half speed" src="assets/comparison-fight.gif"></p>



<a name="close-up-during-a-scene-transition"></a>
<h3 align="center">Close-up during a scene transition</h3>



<p align="center"><img alt="Close-up during a scene transition at half speed" src="assets/comparison-transition.gif"></p>



<a name="rapid-camera-motion"></a>
<h3 align="center">Rapid camera motion</h3>



<p align="center"><img alt="Rapid camera motion at half speed" src="assets/comparison-camera.gif"></p>



<a name="original-interflow-quality-and-interflow-fast"></a>
<h3 align="center">Original, Interflow Quality, and Interflow Fast</h3>



<p align="center"><img alt="Original, Interflow Quality, and Interflow Fast at half speed" src="assets/comparison-three-way.gif"></p>



<a name="benchmark"></a>
<h2 align="center">Benchmark</h2>



<p align="center"><img src="assets/benchmark.gif" alt="Interflow Fast mode processed 1,594 source frames at 1080p and 2× in 6 minutes 14 seconds" width="100%"></p>



<div align="center"><table>

<tr><th align="center">Fast mode · 1080p · 2×</th><th align="center">Result</th></tr>

<tr><td align="center">Source frames</td><td align="center">1,594</td></tr>

<tr><td align="center">Processing time</td><td align="center"><strong>6m 14s</strong></td></tr>

<tr><td align="center">Inference and transfers</td><td align="center">343.04 s</td></tr>

<tr><td align="center">Settled batch size</td><td align="center">8</td></tr>

<tr><td align="center">Average GPU utilization</td><td align="center">82%</td></tr>

</table></div>



<p align="center">This is a single benchmark run. The processing timer starts after the first processed frame.</p>

## Latest Release

<p align="center">
  <a href="[https://github.com/OWNER/REPO/releases/latest](https://github.com/shantanuxix/Interflow-Studio/releases)">
    <img src="https://img.shields.io/github/v/release/OWNER/REPO?style=for-the-badge&label=Latest%20Release&color=8B5CF6" alt="Latest Release">
  </a>
</p>

<p align="center">
  <a href="[https://github.com/OWNER/REPO/releases/latest](https://github.com/shantanuxix/Interflow-Studio/releases)">
    <b>Download Interflow Studio</b>
  </a>
</p>


<a name="support"></a>
<h2 align="center">To Purchase</h2>



<p align="center">Email <a href="mailto:shantanuranjan8@gmail.com">Interflow support</a> </p>
