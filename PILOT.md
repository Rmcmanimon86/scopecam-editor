# ScopeCam Editor — friend pilot pack

Web pilot first. App Store / Play Store later.

Live app: https://rmcmanimon86.github.io/scopecam-editor/app/latest/  
Confirm the header shows **v0.70** (or newer).

---

## 1. One-page brief (copy / paste to friends)

**ScopeCam Editor — private pilot**

**What this is**  
A browser tool for lining up two phone videos of the same stage / timer run into one vertical split-screen clip (face cam + target cam), with sync, overlays, and export. Files stay on your phone — nothing is uploaded to a server.

**Link**  
https://rmcmanimon86.github.io/scopecam-editor/app/latest/

iPhone Safari only for this pilot. Confirm the header says **v0.70** (or newer). If you see an older version, hard-refresh or open in a Private tab.

**What I’d love you to try**
1. Film a short practice set with two phones (or one phone twice).
2. Import both clips → tap Play (both should move) → Auto-sync.
3. Add a simple overlay or elapsed timer if you want.
4. Export once. Keep the screen awake and the tab visible.
5. Reply with: did sync feel right, did export finish, what confused you.

**Setup tips that save pain**
- Close other Safari tabs before importing large MOVs.
- Leave Audio on **Top only** (or Bottom only) for the first try.
- Avoid **Both (blend)** on iPhone until we harden it.
- Optional: Share → Add to Home Screen for a full-screen icon.

**Known rough edges (not you)**
- Safari may reload on huge files — just re-import.
- Export can fail or look incomplete if the phone sleeps mid-render.
- Dual-audio blend preview is limited on iPhone.
- No accounts / cloud library yet — exports live in this browser.

**Privacy**  
Processing is local in Safari. I’m not collecting your videos. Feedback by text/email is perfect.

---

## 2. Pre-invite punch list

Fix or consciously accept these before a broader friend group.

| Priority | Item | Why it matters | Done when |
| --- | --- | --- | --- |
| **P0** | Dual Play + Pause on iPhone | If both panes won’t play together, the product feels broken immediately. | Fresh import → Play plays both; Pause stops both; transport status matches. |
| **P0** | Auto-sync on typical stage MOVs | Friends will judge the product by sync success, not by overlays. | Two ~1–5 min clips sync without reload; offsets apply; Check sync looks close. |
| **P0** | Export with both panes visible | A black/frozen top pane is the #1 trust killer from recent testing. | Export MP4 shows top + bottom for full trim range; Audio Top-only path works. |
| **P1** | Keep-awake / fail UX | iPhone will background Safari; exports die silently without clear recovery. | Visible keep-awake reminder + retry path after fail; no mystery hang. |
| **P1** | Audio mode guidance | Blend still confuses / destabilizes iPhone playback. | Default Top-only; blend labeled as advanced / export-oriented on iPhone. |
| **P1** | First-run empty defaults | Old overlay text from a previous session looks like a bug. | Cold open: no overlay copy, captions empty, Enable overlays off (**shipped in v0.69**). |
| **P2** | Per-clip Look | Friends may want each camera graded separately. | Look tab: brightness, contrast, saturation, warmth, and tint per clip, visible in preview and export (**v0.70**). |
| **P2** | Short onboarding strip | Friends won’t read a long README. | 3-step cue in-app: Import → Sync → Export, plus the Audio tip. |
| **P2** | Feedback channel | You’ll learn nothing if reports are vague. | Ask for: device/iOS, clip lengths, which step failed, screenshot of status line. |
| **Later** | App Store / Play wrapper | Not needed for pilot; Apple often rejects plain web shells. | Only after web loop is reliable for strangers + native extras justified. |

---

## 3. Suggested pilot shape

**Wave 1 — 2–3 trusted friends**  
Same day or weekend. You stay available on text. Goal: can they get one usable export without you remote-controlling Safari.

**Wave 2 — 5–8 after P0s are green**  
Include at least one person who wasn’t coached live. Goal: where does the flow stall without you.

**Skip for now**  
Public links, paid testers, TestFlight wrappers, Android focus — until Wave 1 export success rate is boringly good.

---

## Next concrete move

1. Personally verify the three **P0** rows on your own iPhone with their style of footage.
2. Send the brief to 2 friends this week.
