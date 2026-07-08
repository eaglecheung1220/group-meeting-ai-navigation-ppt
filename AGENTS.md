# AGENTS.md - Group Meeting PPT Project Instructions

This file records the long-term context and working instructions for this Codex workspace. It is intended to help future Codex sessions, possibly on other devices under the same account, continue the same group meeting PPT project without losing the user's preferences and prior decisions.

## Project Context

- User identity in this project: 用户 b / Zhang Yuhao.
- Project type: academic group meeting PPT.
- Presentation language: slides must be in English.
- Oral presentation language: the user will present in Chinese, so speaker scripts and rehearsal notes should be written in Chinese unless otherwise requested.
- Research direction: GNSS/INS/Vision or GNSS/INS/LiDAR integrated navigation, with interest in AI-enhanced fusion.
- Central theme: AI should help integrated navigation estimate observation reliability, semantic reliability, motion representation, and adaptive uncertainty, rather than replace the navigation filter with a black-box positioning network.

## Recommended Deck Title

Preferred title:

> Towards Robust GNSS/INS/Vision Integrated Navigation  
> with Semantic Visual Information and Self-Supervised IMU Representation

Alternative shorter title:

> AI-Enhanced GNSS/INS/Vision Integrated Navigation:  
> From Semantic Vision to Self-Supervised IMU Representation

The first title is preferred because it sounds more formal and academic.

## Visual Style Requirements

The PPT style should follow the user's previous group meeting deck:

- Overall style: academic, formal, clean, and restrained.
- Main color: academic blue / deep blue with white background.
- Font preference: Times New Roman or a very close serif font.
- Layout: neat, grid-aligned, consistent margins, no crowded low-value details.
- Header: use a dark blue title bar on normal content slides when appropriate.
- Page number: usually bottom-right.
- Section divider slides: large centered section number and section title, academic blue and white.
- Body text: English, concise, formal, and audience-facing.
- Use necessary equations and technical diagrams.
- Image sources: mostly extract framework diagrams, system architectures, tables, or result figures from papers.
- Do not use cartoons, playful illustrations, decorative AI art, marketing-style visuals, flashy gradients, or non-serious wording.
- Avoid excessive UI-card style. Academic tables, formulas, block diagrams, and paper figures are preferred.
- Important terms may be emphasized with blue or limited red, but avoid overusing accent colors.

## Previous Style Reference File

The user provided a previous group meeting PDF as a style reference:

`D:\MyWork\20260111 张宇昊 Tightly Coupled Fusion Navigation.pdf`

Observed style:

- 16:9 academic deck.
- Deep blue frame / header bar with white content area.
- Times New Roman-like font.
- Section divider pages with large number circle.
- Main content pages often use:
  - left text / right diagram,
  - left formula / right architecture figure,
  - comparison tables,
  - paper-style figure captions such as `Fig. x. ...`,
  - equation labels such as `Eq. 1`.

## Key Source Paper

The user is focusing on the Wuhan University paper by Chunxi Xia, Xingxing Li, Shengyu Li, and Yuxuan Zhou:

`D:\MyWork\Tightlycoupled GNSSINSVision integration with semantic information via hybrid extended unscented Kalman filtering.pdf`

Paper title:

> Tightly-coupled GNSS/INS/Vision integration with semantic information via hybrid extended-unscented Kalman filtering

Known bibliographic information from the PDF:

- Journal: Measurement, 241 (2025), 115757.
- DOI: `10.1016/j.measurement.2024.115757`
- Keywords: Integrated navigation, Visual feature grading, GNSS, Nonlinear filter.

Core technical takeaway:

- The paper does not simply add semantic segmentation as a visual module.
- It transforms semantic information into visual feature reliability grading and differential filter update strategies.
- PSPNet + Cityscapes is used for semantic segmentation.
- FAST and KLT are used for feature extraction/tracking.
- Visual features are graded as stable, static, or dynamic:
  - dynamic features are rejected,
  - stable features are parameterized and updated instantaneously,
  - static features are processed with delayed MSCKF-like updates.
- GNSS pseudorange and carrier-phase observations, IMU records, and semantic visual measurements are tightly integrated.
- The hybrid EKF-UKF framework uses UKF for high-nonlinearity stable feature updates and INS mechanization, and EKF for GNSS and delayed static feature updates.
- Reported benefit: submeter-level positioning and improved robustness under long-term GNSS outage.

When discussing this paper, phrase the connection to SimCLR carefully:

- Good wording: "SIMCLR inspires robust visual representation learning; the Wuhan University paper shows how semantic visual information can be converted into navigation-useful reliability modeling."
- Avoid claiming that the paper is literally a SimCLR-style method. It is semantically related in spirit, not technically equivalent.

## Content Narrative

The deck's current narrative should be:

1. Complex urban navigation requires robust GNSS/INS/Vision or LiDAR integration.
2. Conventional fusion methods often assume fixed or weakly adaptive observation reliability.
3. Self-supervised and semantic representation learning can provide reliability cues.
4. SIMCLR motivates robust visual representation.
5. TS2Vec motivates multi-scale time-series representation.
6. The Wuhan University semantic visual integration paper provides a concrete navigation-oriented implementation.
7. Future work can extend this idea to self-supervised IMU multi-scale motion representation and adaptive GNSS/Vision/INS fusion.

Recommended central statement:

> AI is introduced as a reliability-aware module for integrated navigation, rather than a black-box positioning model.

## Planned Deck Structure

The user currently wants the deck to roughly follow this structure:

1. Title slide.
2. Contents.
3. `Background & Motivation`.
4. Brief introduction to SimCLR, about 1-2 slides.
5. Brief introduction to TS2Vec, about 1-2 slides.
6. Main paper discussion: Wuhan University semantic GNSS/INS/Vision integration, about 4-5 slides.
7. Future Plans:
   - semantic vision-enhanced integrated navigation,
   - self-supervised IMU representation,
   - GNSS-INS-SIM based simulation platform.
8. Questions for the supervisor / discussion.
9. References.

## Current First Section Status

The first section `Background & Motivation` has already been drafted as a 5-slide PPTX:

`C:\Users\zhangyuhao2\Documents\Codex\2026-07-08\wo-x\outputs\background_motivation.pptx`

Slides:

1. Section divider: `Background & Motivation`
2. Urban navigation requires robustness under sensor degradation
3. Heterogeneous sensors provide complementary navigation constraints
4. Conventional fusion often assumes fixed measurement reliability
5. AI should support reliability-aware fusion rather than replace the filter

The user has seen this PPT. They also said that if PPTX export is problematic, it is acceptable to output each slide as an image one by one.

If continuing from this section:

- Keep slide style consistent.
- Continue numbering and section structure consistently.
- If generating slide images, place final user-facing images under `outputs/`.
- Use `work/` only for scratch scripts, temporary renders, and QA artifacts.

## Background Section Chinese Speaker Script

The user requested Chinese speaking notes for slides after the section divider. Current scripts:

### Slide 2

这一页主要想说明复杂城市环境下，单一传感器很难长期提供稳定可靠的导航信息。

对于 GNSS 来说，它能够提供全局位置约束，但在城市峡谷、高架桥、建筑遮挡等场景中，容易受到信号遮挡、多路径和 NLOS 的影响。INS 或 IMU 的优势是连续、高频、自主，不依赖外部环境，但是它的问题也很明显，就是误差会随时间不断累积。视觉和 LiDAR 能够提供丰富的局部几何约束，尤其在 GNSS 退化时很有价值，但它们也会受到动态目标、光照变化、纹理不足以及遮挡的影响。

所以这里的核心问题不是某一个传感器“不够好”，而是不同传感器的可靠性会随环境快速变化。组合导航系统需要解决的问题，就是在传感器可用性和可靠性都不断变化的情况下，仍然保持导航状态的连续性和准确性。

### Slide 3

这一页进一步总结 GNSS、INS、Vision 和 LiDAR 在组合导航中的互补关系。

GNSS 主要提供全局位置和速度约束，特别是伪距、载波相位和多普勒等原始观测。IMU 提供比其他传感器更高频率的状态递推，是整个系统连续性的基础。视觉通过特征点跟踪和重投影残差提供局部几何约束，而 LiDAR 则可以通过点云、平面、边缘和扫描匹配提供三维结构信息。

正是因为这些传感器的信息来源不同，所以它们适合进行融合。相比松组合只使用各子系统解算结果，紧组合可以直接利用原始观测，在部分传感器退化时保留更多信息。但是，仅仅把多种传感器放到一个滤波器或优化框架里，并不意味着系统一定鲁棒。接下来需要考虑的是：这些观测在不同环境下到底有多可靠。

### Slide 4

这一页用滤波框架说明传统组合导航方法中的一个关键限制。

在常规滤波方法中，系统通过状态方程进行预测，再通过量测方程进行更新。其中过程噪声矩阵 Q 和量测噪声矩阵 R 决定了系统对模型预测和传感器观测的信任程度。但在很多实际系统中，Q 和 R 往往是根据传感器指标或经验参数预先设定的，最多只做一些简单的自适应调整。

这在复杂环境中会带来问题。比如视觉特征通常被统一处理，但不同语义类别的特征可靠性其实不同；动态物体上的特征可能破坏静态世界假设；IMU 在不同运动状态下的噪声特性也不完全一致；GNSS 的 NLOS 和多路径观测则可能引入有偏残差。

因此，传统融合方法的瓶颈不只是传感器是否可用，而是系统是否能够正确判断每个观测的可靠性，并据此调整融合策略。

### Slide 5

这一页是第一部分的总结，也引出后面的 SIMCLR、TS2Vec 和语义视觉论文。

我的理解是，AI 不应该直接替代传统组合导航滤波器，而是应该作为一个可靠性建模和表征学习模块，帮助后端判断“哪些信息更可信、应该如何赋权、是否需要剔除或降权”。

这里可以分成两条线。第一条是语义视觉，通过图像语义信息对视觉特征进行分级，剔除动态或不可靠特征，并利用稳定语义目标作为更可靠的几何约束。第二条是 IMU 自监督表征，通过学习连续 IMU 信号中的多尺度运动模式，识别不同运动状态、异常振动或 bias 变化，从而为过程噪声建模或伪量测约束提供依据。

所以这一页的核心观点是：AI 的价值不是输出一个黑箱定位结果，而是学习每个传感器观测在当前环境下应该如何影响导航状态。后面可以先介绍 SIMCLR 和 TS2Vec 的基本思想，再重点讨论语义视觉如何真正进入组合导航后端。

## Future Plan Direction

The user wants one future plan title for the IMU direction:

> 基于自监督 IMU 多尺度运动表征的 GNSS/视觉/INS 自适应组合导航方法

English rendering for slides:

> Self-Supervised Multi-Scale IMU Motion Representation for Adaptive GNSS/Vision/INS Integrated Navigation

Recommended positioning:

- Treat this as a high-innovation but higher-risk direction.
- Do not claim "nobody has ever done self-supervised IMU learning."
- Safer claim: existing work has explored learned inertial odometry and self-supervised IMU representation, but using TS2Vec-like multi-scale IMU representation as a reliability-aware input to GNSS/Vision/INS fusion remains a promising research direction.

Potential IMU semantic concepts:

- motion regime: stationary, constant velocity, turning, acceleration, deceleration;
- constraint availability: ZUPT, NHC, planar motion, wheel/vehicle motion prior;
- sensor anomaly: vibration, impact, bias jump, abnormal noise;
- observability: whether current motion is informative for bias, yaw, velocity, or scale;
- backend usage: adaptive process noise `Q`, measurement noise `R`, pseudo-measurements, or outlier/anomaly flags.

## Simulation Platform Note

The user also wants to mention an open-source simulation platform in future plans.

Likely platform:

`GNSS-INS-SIM` by Aceinna

GitHub:

`https://github.com/Aceinna/gnss-ins-sim`

Mention it as:

- a simulation platform for generating trajectory, IMU, GNSS/GPS, odometer, and magnetometer-like data;
- useful for early verification of IMU representation, adaptive noise modeling, and GNSS outage scenarios;
- a practical bridge before collecting real-world multi-sensor datasets.

## Discussion Question for Supervisor

Recommended final question:

> Which research route should be prioritized: semantic vision-enhanced integrated navigation with stronger short-term feasibility, self-supervised IMU representation with higher novelty but higher risk, or a GNSS-INS-SIM based simulation platform to explore both directions in parallel?

Chinese version for oral presentation:

> 想请老师帮忙判断一下，后续更适合优先推进哪条路线：一是视觉语义增强组合导航，短期可验证性更强；二是 IMU 自监督多尺度运动表征，创新性更高但风险也更大；还是先基于 GNSS-INS-SIM 搭建仿真验证平台，两条方向并行探索？

## Workflow Preferences

- Use the `presentations` skill when creating or editing PPTX files.
- Use the `pdf` skill when reading or extracting content from PDF papers.
- Use local files and scratch outputs under `work/`; final user-facing PPTX or images should go under `outputs/`.
- If PPTX export works, deliver `.pptx`.
- If PPTX export or editing is unreliable, deliver high-resolution slide images in order and make clear that they can be inserted into PowerPoint.
- For long technical sections, include Chinese speaker scripts when asked.
- Keep future generated slides consistent with the first section's academic-blue style unless the user explicitly changes the style.
