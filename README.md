# mulitmedia_finalproject_group5
# Mulitmedia_Compression
## Topic, Learning objectives, Members, Navigation
### Topic
### Learning objectives
### Members

- 1140312
- 1140329
- 1140337
- 1140347
- 1140350
- 1140353
  
### Navigation
##  [1. Compression Fundamentals](https://harrisonchen853-dotcom.github.io/-harrisonchen853-dotcom-.github.io-mulitmedia_finalproject_group5/section-1.html)
## [2. Image Compression Technologies](https://harrisonchen853-dotcom.github.io/-harrisonchen853-dotcom-.github.io-mulitmedia_finalproject_group5/section-2.html)
## [3. Video Compression Technologies](https://harrisonchen853-dotcom.github.io/-harrisonchen853-dotcom-.github.io-mulitmedia_finalproject_group5/section-3.html)
## [4. Audio Compression Technologies](https://harrisonchen853-dotcom.github.io/-harrisonchen853-dotcom-.github.io-mulitmedia_finalproject_group5/section-4.html)
## [5. Compression of Compression Technologies](https://harrisonchen853-dotcom.github.io/-harrisonchen853-dotcom-.github.io-mulitmedia_finalproject_group5/section-5_1.html)

### 1. Compression of Compression Technologies | **Author:** [陳柏皓] | **Student ID:** [1140350]

---

### 2. Overview and Core Concepts

#### 2.1 The Compression Trade-offs

In multimedia communications, no single compression format excels under every condition. Practical codec selection always revolves around a three-way trade-off among **file size (bit-rate), perceptual quality, and computational complexity**.

In terms of **file size and quality**, next-generation codecs achieve substantial bandwidth savings through more refined prediction and transform mechanisms. For random access applications such as streaming and digital broadcasting, VVC (H.266) achieves an average bit-rate reduction of **36%–37%** compared to HEVC (H.265), while the royalty-free AV1 codec delivers **10%–15%** bit-rate savings over HEVC (which itself saves more than 50% bit-rate over H.264/AVC in subjective visual quality). In web imaging, where images accounted for **41%** of global web page transfer data in 2023, modern formats such as WebP and AVIF reduce page load times by **21%** and **15%**, respectively, compared to compressed JPEG.

However, higher compression efficiency typically comes at the cost of increased **computational complexity and latency**. Empirical benchmarks show that the VVC reference encoder (VTM) requires more than **9 times (959%)** the encoding time of HEVC (HM), with decoding time increasing by **82%**. Similarly, AV1's encoding time exceeds **3 times (317%)** that of HEVC, and its two-pass encoding mode introduces additional latency unsuitable for live streaming. By contrast, in interactive audio, Opus combines a linear prediction layer (SILK) and a Modified Discrete Cosine Transform layer (CELT) to keep algorithmic latency between **5 ms and 65.2 ms**, while allowing developers to tune CPU load versus audio quality dynamically using a complexity scale from 0 to 10.

#### 2.2 Cross-Platform Interoperability and Ecosystem Adoption

Superior technical efficiency does not guarantee immediate replacement of legacy standards; **browser support, hardware decoding availability, and ecosystem standardization** ultimately determine real-world adoption. Although WebP and AVIF outperform traditional formats across all five major browsers (Chrome, Edge, Safari, Opera, and Firefox), large-scale web crawling shows that JPEG and PNG still dominate the web, with WebP adoption hovering around only **4%**. In audio, the IETF-standardized Opus codec decouples encoder and decoder sampling rates, ensuring seamless interoperability across diverse bandwidths and channel configurations.

---

### 3. Student-Created Technical Diagram: Compression Selection Decision Tree

![Decision tree flowchart for selecting optimal image, video, and audio compression formats based on latency, quality, compatibility, and computational constraints.](https://duk.tw/OaUU68.png)

*Figure 1: Practical decision tree for selecting multimedia compression formats across image, video, and audio domains, balancing bit-rate savings, latency, and cross-platform compatibility. (Grounded in Fraunhofer HHI 2021, IETF RFC 6716, and arXiv:2310.00788).*

### How to Use the Multimedia Compression Selection Decision Tree
&gt;
&gt; Selecting an optimal compression technology requires balancing file size, perceptual quality, computational complexity, and cross-platform compatibility. Starting from the media type, this decision tree guides practitioners through key engineering trade-offs:
&gt;
&gt; - **Image Branch:** If lossless quality or alpha transparency is required, **PNG** or **Lossless WebP** is recommended. For lossy web delivery, **AVIF** and **WebP** should be prioritized—achieving 15% to 21% faster page load times across major browsers compared to compressed **JPEG**—while retaining JPEG as a universal fallback for legacy environments.
&gt; - **Video Branch:** For real-time, low-latency interactive applications, encoders configured with low-latency profiles (such as **HEVC** or **H.264**) remain essential. For Video-on-Demand (VOD) and streaming where offline encoding time is acceptable, **AV1** offers a royalty-free solution with 10%–15% bit-rate savings over HEVC, whereas **VVC (H.266)** delivers the highest compression efficiency (36%–37% bit-rate savings over HEVC) at the expense of significantly higher CPU/decoding complexity. **HEVC / H.264** remains the safest choice when broad legacy hardware compatibility is required.
&gt; - **Audio Branch:** For real-time voice communication and VoIP/WebRTC, **Opus** is the ideal standard, offering ultra-low algorithmic latency (5–65.2 ms) and seamless bit-rate scaling from 6 to 510 kbps. For music archival or high-fidelity streaming, **FLAC** provides lossless preservation, while high-bitrate **Opus** or **AAC** delivers transparent perceptual quality.

---

### 4. Structured Synthesis and Comparison Tables

#### Table 1: Cross-Media Compression Format Comparison

| Media Type | Format / Codec | Key Architecture &amp; Features | Compression Efficiency (Empirical) | Complexity, Latency &amp; Compatibility |
| :--- | :--- | :--- | :--- | :--- |
| **Image** | **JPEG / PNG** | Legacy lossy (JPEG) and lossless (PNG) standards | Higher bandwidth usage; serves as the baseline for web imagery | Dominates real-world web usage; universal native platform compatibility |
| **Image** | **WebP / AVIF** | Modern web formats supporting lossy, lossless, and advanced intra coding | Reduces web page load times by **21%** (WebP) and **15%** (AVIF) vs. compressed JPEG | Strong performance across 5 major browsers, yet real-world web adoption remains low (~**4%** for WebP) |
| **Image** | **JPEG XL / JPEG AI** | Next-generation and AI-driven standards led by ISO/IEC JPEG Working Group | Engineered for high-efficiency compression and future visual modalities (JPEG AI standardized in 2025) | Emerging standards transitioning into broader browser and hardware ecosystems |
| **Video** | **HEVC (H.265)** | ITU-T / ISO/IEC international standard (2013) | 40%–45% objective (PSNR) and &gt;50% subjective bit-rate savings over H.264/AVC | Serves as the 100% runtime baseline; mature hardware and cross-platform decoding support |
| **Video** | **AV1** | Royalty-free open codec by Alliance for Open Media (AOM), derived from VP9 | **10%–15%** bit-rate savings over HEVC in random access (**14%** for UHD) | Encoding time is **317%** of HEVC; decoding time is only **66%** (34% faster than HEVC); two-pass mode adds latency |
| **Video** | **VVC (H.266)** | Next-generation ITU-T / ISO/IEC standard (approved 2020) | **36%–37%** bit-rate savings over HEVC (**42%** for UHD) and **25%–29%** over AV1 | Encoding time reaches **959%** of HEVC (~3x AV1); decoding time is **182%** (~2.7x AV1) |
| **Audio** | **Opus** | IETF RFC 6716 hybrid codec combining SILK (LP) and CELT (MDCT) | Scales seamlessly from **6 kbit/s** narrowband speech to **510 kbit/s** fullband stereo music | Ultra-low algorithmic delay (**5–65.2 ms**); 0–10 complexity tuning and in-band FEC for packet loss |

### Table 2: Practical Media Compression Selection Guide

| Use Case / Scenario | Recommended Format / Stack | Engineering Rationale (Source-Grounded) |
| :--- | :--- | :--- |
| **Real-Time Voice &amp; Video Conferencing** (VoIP, WebRTC, Online Classes) | **Opus** (with 20 ms low-latency frames) | Delivers 5–65.2 ms algorithmic delay, switches seamlessly between speech (SILK) and music (CELT), and provides built-in Forward Error Correction (FEC) against packet loss. |
| **High-Definition Video-on-Demand** (4K UHD Streaming) | **AV1** or **VVC (H.266)** (paired with VMAF optimization) | VOD workflows tolerate longer offline encoding times to capture 10%–42% bandwidth savings; platforms should use **VMAF** instead of PSNR to construct optimal bitrate-quality convex hulls. |
| **Web Image Load Optimization** | **WebP / AVIF** (with **JPEG** fallback) | WebP and AVIF accelerate page load speeds by 21% and 15% across major browsers, while retaining JPEG via the HTML `<picture>` element ensures compatibility with legacy clients. |
| **Live Broadcast &amp; Low-Latency Streaming** | **HEVC** or single-pass low-latency encoder profiles | Avoids the multi-pass latency and extreme encoding runtime of VTM/AV1 reference settings while maintaining 1–2 second Random Access Points (IRAP) for rapid channel switching. |

---

### 5. Real-World Applications

#### Case 1: Netflix's VMAF Perceptual Quality Assessment and Dynamic Optimizer

Netflix engineering teams observed that traditional metrics such as PSNR and SSIM fail to correlate reliably with human visual perception of compression artifacts and scaling blur. To address this, Netflix developed and open-sourced **VMAF (Video Multi-method Assessment Fusion)**, a machine-learning-based perceptual quality metric (scored 0–100, where ~85 indicates good visual quality). In production, VMAF is used to benchmark codecs (H.264, HEVC, AV1) along their Pareto fronts and power Netflix's **Dynamic Optimizer**, which tailors per-shot resolution and bitrate ladders for specific viewing conditions (e.g., 1080p TV at 3H distance, mobile devices at &gt;3H, and 4K TVs at 1.5H).

#### Case 2: Cross-Browser Web Image Optimization Strategy

According to empirical research by Benedikt Dornauer and Michael Felderer (2023), images constitute **41%** of web page transfer volume, directly impacting user experience and bandwidth costs. Testing across Chrome, Edge, Safari, Opera, and Firefox confirmed that WebP and AVIF speed up page load times by **21%** and **15%**, respectively, compared to JPEG. Consequently, modern front-end engineers implement responsive delivery using the HTML5 `<picture>` element—serving AVIF or WebP to modern browsers while falling back to JPEG for legacy compatibility.

---

### 6. Annotated External Resources

1. **Compression efficiency analysis of AV1, VVC, and HEVC for random access applications** (Academic Paper)
   - **Authors / Organization:** Tung Nguyen, Detlev Marpe (Fraunhofer HHI / APSIPA, 2021)
   - **URL:** [https://upload.wikimedia.org/wikipedia/commons/1/19/Compression-efficiency-analysis-of-av1-vvc-and-hevc-for-random-access-applications.pdf](https://upload.wikimedia.org/wikipedia/commons/1/19/Compression-efficiency-analysis-of-av1-vvc-and-hevc-for-random-access-applications.pdf)
   - **Supported Concepts:** Rate-distortion (RD) curves, bit-rate savings, and encoding/decoding runtime complexity of AV1, VVC, and HEVC in random access configurations.
   - **Why Recommended:** Authored by Fraunhofer HHI using standardized JVET Common Test Conditions (CTC), providing reproducible and objective quantitative benchmarks across modern video codecs.

2. **RFC 6716: Definition of the Opus Audio Codec** (Internet Technical Standard)
   - **Authors / Organization:** JM. Valin, K. Vos, T. Terriberry (IETF, 2012)
   - **URL:** [https://www.rfc-editor.org/info/rfc6716](https://www.rfc-editor.org/info/rfc6716)
   - **Supported Concepts:** Hybrid SILK/CELT architecture, dynamic bit-rate scaling (6–510 kbit/s), algorithmic latency (5–65.2 ms), and cross-bandwidth interoperability.
   - **Why Recommended:** The official IETF standard defining the mathematical models, packet structure, and complexity controls of the core audio codec powering WebRTC and real-time communications.

3. **Web Image Formats: Assessment of Their Real-World-Usage and Performance across Popular Web Browsers** (Academic Paper)
   - **Authors / Organization:** Benedikt Dornauer, Michael Felderer (arXiv:2310.00788 / PROFES, 2023)
   - **URL:** [https://arxiv.org/abs/2310.00788](https://arxiv.org/abs/2310.00788)
   - **Supported Concepts:** Browser rendering performance of JPEG, PNG, WebP, and AVIF across five major browsers, contrasted with real-world web adoption rates.
   - **Why Recommended:** Combines large-scale web crawling with controlled browser benchmarks, quantifying the gap between theoretical format efficiency and practical industry adoption.

4. **VMAF: The Journey Continues** (Industry Engineering Report)
   - **Authors / Organization:** Zhi Li, Christos Bampis et al. (Netflix Technology Blog, 2018)
   - **URL:** [https://netflixtechblog.com/vmaf-the-journey-continues-44b51ee9ed12](https://netflixtechblog.com/vmaf-the-journey-continues-44b51ee9ed12)
   - **Supported Concepts:** Perceptual video quality assessment (VMAF), viewing distance models (1080p, mobile, 4K), and dynamic encoding optimization.
   - **Why Recommended:** Explains how Netflix bridges the gap between traditional PSNR metrics and human visual perception, detailing best practices and limitations for codec comparison.

5. **JPEG Official Web Site** (International Standards Organization)
   - **Organization:** ISO/IEC JTC 1/SC 29/WG 1 (Joint Photographic Experts Group)
   - **URL:** [https://jpeg.org/](https://jpeg.org/)
   - **Supported Concepts:** Evolution of international image compression standards, including JPEG 1, JPEG 2000, JPEG XL, JPEG AI, and JPEG Trust.
   - **Why Recommended:** The authoritative portal for the international JPEG committee, offering primary updates on emerging AI-driven image coding (JPEG AI) and digital media trust standards.

---

### 7. Conceptual Connections to Other Sections

While this section evaluates the macro-level loading speed and file-size trade-offs of web image formats like JPEG and AVIF, the underlying Discrete Cosine Transform (DCT), quantization tables, and lossless prediction mechanisms are covered in detail in [Section 2: Image Compression Technologies](section-2.html).

Our comparison highlights how VVC and AV1 achieve 10%–37% bit-rate savings under random access (IRAP) constraints; to understand how inter-frame prediction, motion estimation, and I/P/B frame structures enable these gains, refer to [Section 3: Video Compression Technologies](section-3.html).

Finally, to explore the psychoacoustic principles and perceptual coding foundations that allow Opus to scale dynamically between 6 and 510 kbit/s across its SILK and CELT layers, visit [Section 4: Audio Compression Technologies](section-4.html).

---

### 8. Learning Reflection

#### 8.1 Key Takeaways

Comparing compression standards across image, video, and audio domains revealed that multimedia engineering is fundamentally an exercise in balancing trade-offs. Previously, I assumed codec evolution was solely about minimizing file size. Examining empirical benchmarks and IETF/ITU specifications demonstrated that production decisions must equally weigh encoding/decoding compute costs, real-time latency, viewing distance, and cross-platform compatibility.

#### 8.2 Technical Limitations and Common Misconceptions

A widespread misconception is that **"next-generation formats with higher compression ratios (such as VVC or AVIF) should immediately replace older standards in all scenarios."** In reality, although VVC saves 36%–37% bit-rate over HEVC, its reference encoder requires nearly 10x the encoding time and 1.82x the decoding time, making it impractical for compute-constrained live streaming or legacy mobile hardware. Similarly, quality metrics have limitations: while VMAF outperforms PSNR, it still lacks full chroma feature support for HDR/wide-color-gamut evaluation and cannot capture temporal rebuffering effects across long video sessions.

#### 8.3 Verified Claim and Source

- **Verified Claim:** In random access streaming and broadcast applications, both AV1 and VVC (H.266) outperform HEVC (H.265) in compression efficiency—with VVC achieving **36%–37%** bit-rate savings and AV1 achieving **10%–15%** savings—at the cost of VVC requiring roughly **300%** of AV1's encoding runtime and **270%** of AV1's decoding runtime.
- **Verification Source:** Tung Nguyen &amp; Detlev Marpe (Fraunhofer HHI), *Compression efficiency analysis of AV1, VVC, and HEVC for random access applications*, APSIPA Transactions on Signal and Information Processing (2021).

---

### 9. AI and Source Use Statement

During the creation of this webpage, **Gemini** was used to assist in structuring the page outline, organizing the cross-media comparison tables, generating the decision tree diagram (*Figure 1*), and refining the English technical prose. All technical specifications, bit-rate savings percentages, algorithmic latency figures, and real-world case studies were manually verified against the five authoritative academic papers, IETF standards, and official standards documentation listed above to ensure accuracy and academic integrity.

</picture></picture>
## [6.Applications and Emerging Developments](https://harrisonchen853-dotcom.github.io/-harrisonchen853-dotcom-.github.io-mulitmedia_finalproject_group5/section-6.html)
## Resource library
## Team contributions
