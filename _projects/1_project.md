---
layout: page
title: Perception of F0 Perturbations across Many Languages
description: First Main Project
img: assets/img/paradigm.png
importance: 1
category: Empirical
related_publications: true
---

### Listen to the stimuli

Each stimulus is a resynthesized /di/ syllable (250&nbsp;ms, 75&nbsp;dB) with a steady-state fundamental frequency (F0) of 150&nbsp;Hz. In the **target tones**, the F0 at syllable onset is perturbed by ±10 to ±40&nbsp;Hz and returns to the steady state over a transition lasting 20–140&nbsp;ms; flat targets stay at 150&nbsp;Hz throughout. Participants are asked to match the **start** of the target using a slider whose positions play flat **response tones** from 100 to 200&nbsp;Hz in 5&nbsp;Hz steps. On every adjustment the target is replayed, followed by the updated response tone. (Catch trials are on-screen instruction checks — e.g. "set the slider to the left-most tick" — and involve no special audio.)

The full set comprises 63 target tokens (±10/20/30/40&nbsp;Hz × 7 transition times, plus flat tokens) and 21 response tones. The examples below span the corners of that design.

#### Target tones

<table class="table" style="vertical-align: middle;">
  <thead>
    <tr><th>Example</th><th>Onset F0</th><th>Transition</th><th style="min-width:130px;">Schematic F0</th><th>Listen</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>Flat (no perturbation)</td><td>150 Hz</td><td>&mdash;</td>
      <td><svg viewBox="0 0 120 40" width="120" height="40" aria-label="Flat F0 at 150 Hz"><line x1="0" y1="20" x2="120" y2="20" stroke="#999" stroke-dasharray="3 3" stroke-width="1"/><path d="M0,20 L120,20" fill="none" stroke="#EC7939" stroke-width="2.5"/></svg></td>
      <td><audio controls preload="none" style="width:230px; height:32px;" src="{{ '/assets/audio/stimuli/07_di_150hz_75db_250ff-000-100.wav' | relative_url }}"></audio></td>
    </tr>
    <tr>
      <td>Onset raised +10 Hz</td><td>160 &rarr; 150 Hz</td><td>100 ms</td>
      <td><svg viewBox="0 0 120 40" width="120" height="40" aria-label="F0 from 160 to 150 Hz over 100 ms"><line x1="0" y1="20" x2="120" y2="20" stroke="#999" stroke-dasharray="3 3" stroke-width="1"/><path d="M0,16.8 L48,20 L120,20" fill="none" stroke="#EC7939" stroke-width="2.5"/></svg></td>
      <td><audio controls preload="none" style="width:230px; height:32px;" src="{{ '/assets/audio/stimuli/07_di_150hz_75db_250ff-10p-100.wav' | relative_url }}"></audio></td>
    </tr>
    <tr>
      <td>Onset lowered &minus;10 Hz</td><td>140 &rarr; 150 Hz</td><td>100 ms</td>
      <td><svg viewBox="0 0 120 40" width="120" height="40" aria-label="F0 from 140 to 150 Hz over 100 ms"><line x1="0" y1="20" x2="120" y2="20" stroke="#999" stroke-dasharray="3 3" stroke-width="1"/><path d="M0,23.2 L48,20 L120,20" fill="none" stroke="#EC7939" stroke-width="2.5"/></svg></td>
      <td><audio controls preload="none" style="width:230px; height:32px;" src="{{ '/assets/audio/stimuli/07_di_150hz_75db_250ff-10n-100.wav' | relative_url }}"></audio></td>
    </tr>
    <tr>
      <td>Onset raised +40 Hz, slow return</td><td>190 &rarr; 150 Hz</td><td>140 ms</td>
      <td><svg viewBox="0 0 120 40" width="120" height="40" aria-label="F0 from 190 to 150 Hz over 140 ms"><line x1="0" y1="20" x2="120" y2="20" stroke="#999" stroke-dasharray="3 3" stroke-width="1"/><path d="M0,7.2 L67.2,20 L120,20" fill="none" stroke="#EC7939" stroke-width="2.5"/></svg></td>
      <td><audio controls preload="none" style="width:230px; height:32px;" src="{{ '/assets/audio/stimuli/07_di_150hz_75db_250ff-40p-140.wav' | relative_url }}"></audio></td>
    </tr>
    <tr>
      <td>Onset lowered &minus;40 Hz, slow return</td><td>110 &rarr; 150 Hz</td><td>140 ms</td>
      <td><svg viewBox="0 0 120 40" width="120" height="40" aria-label="F0 from 110 to 150 Hz over 140 ms"><line x1="0" y1="20" x2="120" y2="20" stroke="#999" stroke-dasharray="3 3" stroke-width="1"/><path d="M0,32.8 L67.2,20 L120,20" fill="none" stroke="#EC7939" stroke-width="2.5"/></svg></td>
      <td><audio controls preload="none" style="width:230px; height:32px;" src="{{ '/assets/audio/stimuli/07_di_150hz_75db_250ff-40n-140.wav' | relative_url }}"></audio></td>
    </tr>
    <tr>
      <td>Onset raised +40 Hz, fast return</td><td>190 &rarr; 150 Hz</td><td>20 ms</td>
      <td><svg viewBox="0 0 120 40" width="120" height="40" aria-label="F0 from 190 to 150 Hz over 20 ms"><line x1="0" y1="20" x2="120" y2="20" stroke="#999" stroke-dasharray="3 3" stroke-width="1"/><path d="M0,7.2 L9.6,20 L120,20" fill="none" stroke="#EC7939" stroke-width="2.5"/></svg></td>
      <td><audio controls preload="none" style="width:230px; height:32px;" src="{{ '/assets/audio/stimuli/07_di_150hz_75db_250ff-40p-20.wav' | relative_url }}"></audio></td>
    </tr>
    <tr>
      <td>Onset lowered &minus;40 Hz, fast return</td><td>110 &rarr; 150 Hz</td><td>20 ms</td>
      <td><svg viewBox="0 0 120 40" width="120" height="40" aria-label="F0 from 110 to 150 Hz over 20 ms"><line x1="0" y1="20" x2="120" y2="20" stroke="#999" stroke-dasharray="3 3" stroke-width="1"/><path d="M0,32.8 L9.6,20 L120,20" fill="none" stroke="#EC7939" stroke-width="2.5"/></svg></td>
      <td><audio controls preload="none" style="width:230px; height:32px;" src="{{ '/assets/audio/stimuli/07_di_150hz_75db_250ff-40n-20.wav' | relative_url }}"></audio></td>
    </tr>
  </tbody>
</table>

<small>Trajectory sketches are schematic (time 0–250&nbsp;ms, F0 axis 100–200&nbsp;Hz; dashed line = 150&nbsp;Hz steady state), not measured contours.</small>

#### Response tones

Flat /di/ tokens played by the slider; the full bank runs from 100 to 200&nbsp;Hz in 5&nbsp;Hz steps.

<table class="table" style="vertical-align: middle;">
  <thead>
    <tr><th>Example</th><th>F0</th><th style="min-width:130px;">Schematic F0</th><th>Listen</th></tr>
  </thead>
  <tbody>
    <tr>
      <td>Lowest slider position</td><td>100 Hz</td>
      <td><svg viewBox="0 0 120 40" width="120" height="40" aria-label="Flat F0 at 100 Hz"><line x1="0" y1="20" x2="120" y2="20" stroke="#999" stroke-dasharray="3 3" stroke-width="1"/><path d="M0,36 L120,36" fill="none" stroke="#7153A1" stroke-width="2.5"/></svg></td>
      <td><audio controls preload="none" style="width:230px; height:32px;" src="{{ '/assets/audio/stimuli/di_100hz_75db_250ff.wav' | relative_url }}"></audio></td>
    </tr>
    <tr>
      <td>Middle (starting) position</td><td>150 Hz</td>
      <td><svg viewBox="0 0 120 40" width="120" height="40" aria-label="Flat F0 at 150 Hz"><line x1="0" y1="20" x2="120" y2="20" stroke="#999" stroke-dasharray="3 3" stroke-width="1"/><path d="M0,20 L120,20" fill="none" stroke="#7153A1" stroke-width="2.5"/></svg></td>
      <td><audio controls preload="none" style="width:230px; height:32px;" src="{{ '/assets/audio/stimuli/di_150hz_75db_250ff.wav' | relative_url }}"></audio></td>
    </tr>
    <tr>
      <td>Highest slider position</td><td>200 Hz</td>
      <td><svg viewBox="0 0 120 40" width="120" height="40" aria-label="Flat F0 at 200 Hz"><line x1="0" y1="20" x2="120" y2="20" stroke="#999" stroke-dasharray="3 3" stroke-width="1"/><path d="M0,4 L120,4" fill="none" stroke="#7153A1" stroke-width="2.5"/></svg></td>
      <td><audio controls preload="none" style="width:230px; height:32px;" src="{{ '/assets/audio/stimuli/di_200hz_75db_250ff.wav' | relative_url }}"></audio></td>
    </tr>
  </tbody>
</table>

#### Hear one trial as participants do

A trial opens with the target tone, followed by the response tone at the slider's current position. The demo below plays the &minus;40&nbsp;Hz / 140&nbsp;ms target, then the response tone at the slider's starting position (150&nbsp;Hz) — the first thing a participant hears on such a trial.

<p>
  <button id="mt-demo-btn" type="button" style="font-size:1rem; padding:0.5rem 1.5rem; border-radius:999px; border:2px solid #EC7939; background:#EC7939; color:#FFF7EE; cursor:pointer;">&#9654;&nbsp; Play target, then response</button>
</p>
<audio id="mt-demo-target" preload="none" src="{{ '/assets/audio/stimuli/07_di_150hz_75db_250ff-40n-140.wav' | relative_url }}"></audio>
<audio id="mt-demo-response" preload="none" src="{{ '/assets/audio/stimuli/di_150hz_75db_250ff.wav' | relative_url }}"></audio>
<script>
  (function () {
    var btn = document.getElementById('mt-demo-btn');
    var tgt = document.getElementById('mt-demo-target');
    var rsp = document.getElementById('mt-demo-response');
    if (!btn || !tgt || !rsp) return;
    btn.addEventListener('click', function () {
      btn.disabled = true;
      btn.style.opacity = '0.6';
      var done = function () { btn.disabled = false; btn.style.opacity = '1'; };
      tgt.currentTime = 0;
      rsp.currentTime = 0;
      tgt.onended = function () { setTimeout(function () { rsp.play().catch(done); }, 400); };
      rsp.onended = done;
      tgt.play().catch(done);
    });
  })();
</script>

To experience the full interface (interactive tutorial and the animated, narrated guide), open the experiment's walkthrough mode directly: <a href="https://run.pavlovia.org/chenzi/manytones_v4/?guide=1" target="_blank" rel="noopener">guided tour of the task</a>.

<small><strong>Terms of use.</strong> The audio on this page is <strong>not</strong> released under an open licence. It is derived from a recording of a human speaker whose consent covers use in the ManyTones study only, and it is provided here solely so that readers and reviewers can listen to, inspect and verify the stimuli reported in that study. Please do not redistribute the files or reuse them as stimuli, training data or source material in other work without prior written permission from the ManyTones team.</small>

### Big Team Science Conference

[Slides ↗]({{ '/assets/html/bts_talk.html' | relative_url }})

<div style="position: relative; width: 100%; padding-bottom: 56.25%; height: 0; overflow: hidden; border: 1px solid #e5e5e5; border-radius: 8px;">
  <iframe
    src="{{ '/assets/html/bts_talk.html' | relative_url }}"
    title="Big Team Science Conference Presentation"
    style="position: absolute; top: 0; left: 0; width: 100%; height: 100%; border: 0;"
    loading="lazy"
    allowfullscreen
  ></iframe>
</div>

<p style="margin-top: 0.75rem;">
  <a class="btn" href="{{ '/assets/html/bts_talk.html' | relative_url }}" target="_blank" rel="noopener">Open slides in a new tab</a>
</p>
