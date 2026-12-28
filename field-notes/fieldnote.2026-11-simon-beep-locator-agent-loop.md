---
id: "fieldnote:2026-11-simon-beep-locator-agent-loop"
title: "Field Note — Simon Willison Beep Locator: sensing agent with real-world validation"
type: fieldnote
category: "AI Knowledge Base / Research Field Notes"
status: "Active"
last_reviewed: 2026-12-27
source_urls:
  - "https://simonwillison.net/2026/Nov/9/mysterious-beeps/"
  - "https://github.com/simonw/beep-locator"
  - "https://www.cs.purdue.edu/homes/chunyi/pubs/sensys106-beepbeep.pdf"
  - "https://www.microsoft.com/en-us/research/publication/beepbeep-a-high-accuracy-acoustic-ranging-system-using-cots-mobile-devices/?lang=zh-cn"
related_ids:
  - "concept:agent-harness"
  - "concept:agent-evaluation"
  - "concept:agent-observability-trace"
evidence_status: "first-person public case; synthetic geometric counterexample rerun 2026-12-28; no audio or hardware reproduction"
---

# Field Note — Simon Willison Beep Locator: sensing agent with real-world validation

## 复核｜2026-12-27：新增一个传感器，为什么可能毫无帮助？

Simon Willison 的[项目报告](https://simonwillison.net/2026/Nov/9/mysterious-beeps/) 描述利用多台带麦克风设备寻找间歇声响。Claude Code 辅助制作 Beep Locator；作者用已知位置的掌声检查定位，再回放片段确认目标声响，最终按估计范围查找物体。约四十厘米是作者这次报告的范围，不是跨房间定位精度基准。

设备间主动发声测距与未知声源的定位不同。[BeepBeep 原论文](https://www.cs.purdue.edu/homes/chunyi/pubs/sensys106-beepbeep.pdf) 的[作者机构摘要](https://www.microsoft.com/en-us/research/publication/beepbeep-a-high-accuracy-acoustic-ranging-system-using-cots-mobile-devices/?lang=zh-cn) 描述双向发声、自录音与采样计数，利用两边记录的间隔差消去共同的等待时间（理想情况下为两倍传播时间）。本轮仅核对机构摘要，没有全文复核原 PDF。实际系统还需考虑设备自身扬声器与麦克风的距离、回声与采样时钟。

未知声源不受控制，绝对发声时间未知；比较相对到达时间需要录音时间轴对齐。项目的参考同步音和缓存机制用已知声源帮助对齐。作者也记录了自动定位不理想时人工拖动设备图标的回退。已知位置的测试音检查位置误差，回放确认信号身份，最终实物检查则是独立结果。几个门不能互替。

### 几何反例与复算

三只接收器坐标 (0,0)、(2,0)、(4,0)，候选声源 (1,1) 与 (1,-1)。取声速 343 m/s，直达声和已对齐时轴。两候选在前三点相对时差均为 0、0、5.0964 ms；重复测量或在线上加第四点不能打破镜像歧义。将第四点放在 (1,2)，两候选相对第一点的时差约为 -1.2076 与 4.6233 ms，相差 5.8309 ms。仅移开至 (1,0.1) 时差约 0.5831 ms，测量误差可能掩盖差异。新增观测要能区分竞争解释，而非仅增加数量。

```javascript
function delays(p,s){
 const ds=s.map(q=>Math.hypot(p[0]-q[0],p[1]-q[1]));
 return ds.map(x=>1000*(x-ds[0])/343)
}
const sensors=[[0,0],[2,0],[4,0],[1,2]];
const a=delays([1,1],sensors),b=delays([1,-1],sensors);
if(!a.slice(0,3).every((v,i)=>v===b[i]))throw Error("symmetry");
if(Math.abs(b[3]-a[3]-2000/343)>=1e-8)throw Error("difference");
console.log(a,b,b[3]-a[3]);
```

12 月 28 日独立复算两项断言通过。算例是后续研究设计，不代表作者家庭布置；未运行仓库、录音、实测音频或证明唯一定位。应在获得参与者同意的受控场地测试真实误差，再比较候选位置的预测差和误差区间。历史原始讨论锚点缺失，旧笔记的运行、隐私和验证边界保留。

---

## 历史公开档案（保留原判断）

# Field Note — Simon Willison Beep Locator: sensing agent with real-world validation

> 公开工程研究笔记。不能将单一来源的实验/案例归因推广为独立生产结论。

## Provenance

Independent builder Simon Willison's 2026-11-09 [firsthand project report](https://simonwillison.net/2026/Nov/9/mysterious-beeps/) and [GitHub source](https://github.com/simonw/beep-locator). The author says he located an intermittent chirp to within roughly 40 cm and found an old carbon-monoxide detector; that is an independent first-person demonstration, **not** a controlled localization benchmark.

## Problem and method (reproducible beyond audio)

He had sporadic environmental beeps and did not want to search many boxes. With Claude Code, designed a Python/WebSocket coordinator and multiple laptops/phones/tablets as browser microphone/speaker sensors. System calibrates rough device positions with chirps/claps, observes sound events, keeps timed audio, compares arrival times and loudness, identifies recurring target frequency, and estimates source. The key agent workflow was not one prompt: a written `problem.md` → relevant published acoustic-localization method (BeepBeep paper) → minimal working prototype → simulation and controlled claps → real device feedback → revise detection and positioning → audio replay + human labels → move sensors to tighten estimate → physical check.

## Strong engineering pattern

```txt
Problem specification
  → scientific / technical reference
  → isolated sensor interface
  → simulated signal & regression test
  → real-world observation
  → uncertainty estimate
  → human event-label gate
  → action in physical world
  → verified outcome and retained artifacts
```

The novelty is **agent-produced software closing a real sensor feedback loop** and retaining falsifiable evidence, not the fundamental TDOA/acoustic triangulation algorithm from older literature.

## Repo traction and code-value judgment

As of 2026-11-16: 50 GitHub stars, 1 fork, 11 commits; includes `problem.md`, `tests/`, project package and logs. Star velocity, broad adoption, and multi-maintainer stability unproven. Study the code for compact end-to-end sensing, WebAudio-device bridge, event validation, simulation and iterative instrumentation, not social popularity.

## Quality gates, costs and failure modes

- Simulate before deployment. Test with known sound source and independent claps; don't accept a coordinate without uncertainty and physically plausible time differences.
- Devices differ in browser microphone latency, scheduling drift, room echo, gain and audio permissions. Calibration can be inaccurate; fallback manually positioned sensors.
- Most important: replay short detections for **human confirmation** of the target chirp before automatic tracking; preserve sensor logs and clips where privacy permits.
- The repo can install/replace executable modules over its WebSocket channel in an experimental hot-update mode: run **only with trusted devices on a private LAN**, audit the update surface, and avoid exposure over public internet.
- Multi-device setup costs time and imposes mic/privacy considerations even when APIs are free. Don't mistake a successful personal experiment for production-grade safety sensor equipment.

## Transferable engineering method

The feedback loop transfers to operational observability and evaluation: use controlled observations, known ground truth, human event labeling and independent verification.



Build into a portfolio a general “agent observing external state” mini-lab: define external signals → collect controlled observations → simulate → detect → human label → update hypothesis → evidence-rich dashboard and final verification. The idea transfers to browser agents, operational observability, hardware experiments, AI evaluations and automated testing. This is more convincing than a visual demo that has no measurable ground truth.

Related Concept IDs: `concept:agent-harness`, `concept:agent-evaluation`, `concept:agent-observability-trace`. Evidence: primary independent builder account with public code; generalized robustness not established.
