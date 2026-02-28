# 5 — Model Capabilities & Limits

---

## Hard Limits

if you go above these limits will cause incorrect rendering

| Limit | Value | Notes |
|---|---|---|
| Max effect lifetime | **30 seconds** | Effects that run after 30 seconds get removed |

| Effect scale range | **0.1 – 5.0** | Values outside of these gets clamped |

| Simultaneous active effects | **Unlimited** | No cap enforced but too much will cause performance issues |

---

## Geometry

**Mesh elements** 🔴 Not supported 

**Locator elements** 🔴 Not supported (but soon i'll add them)

**Text display elements** 🔴 Not supported

`inflate` 🔴 Not applied **Inflate value is parsed but not used at render time**

---

## Animation

**Multiple animations in one file ** 🟡 Partial Only the **first** animation plays

**Animation blending** 🔴 Not supported since only 1 animation plays there is no need for animation blending

**MoLang expressions as keyframe values** 🔴 Not supported

**Particle keyframes** 🔴 Not supported

**Sound keyframes** 🔴 Not supported
