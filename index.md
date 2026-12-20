---
layout: landing
title: PillCount — AI Pill Counter App for iPhone, iPad & Android
description: Count pills, tablets, and capsules in seconds with your phone camera. 100% on-device AI pill counter with live mode, mixed-pill alerts, DIN/NPN/NDC barcode scanning, and PDF inventory reports.
image: /assets/images/app-icon.png
---

<header class="site-header">
  <div class="container nav-bar">
    <a class="brand-mark" href="{{ '/' | relative_url }}">
      <img src="{{ '/assets/images/app-icon.png' | relative_url }}" alt="PillCount app icon" width="34" height="34" />
      <span>PillCount</span>
    </a>
    <nav class="nav-links" aria-label="Primary navigation">
      <a class="hide-mobile" href="#workflow">Features</a>
      <a class="hide-mobile" href="#privacy">On-Device Privacy</a>
      <a class="hide-mobile" href="#pricing">Pricing</a>
      <a class="hide-mobile" href="#faq">FAQ</a>
      <a href="{{ '/support.html' | relative_url }}">Support</a>
      <a class="nav-cta" href="#download">Get the App</a>
    </nav>
  </div>
</header>

<main id="main-content">
  <section class="hero" id="download">
    <div class="container hero-grid">
      <div>
        <div class="hero-badge">
          <span class="hero-badge-dot" aria-hidden="true"></span>
          <span>iOS, iPadOS &amp; Android · 74 Languages</span>
        </div>
        <h1>Count pills in seconds with your phone camera.</h1>
        <p class="hero-lead">
          PillCount turns any iPhone, iPad, or Android camera into a fast, verifiable pill counter. Pour tablets onto a flat surface, watch the count update live, and keep every image 100% on your device.
        </p>

        <div class="store-actions">
          <a
            class="store-btn store-btn-primary"
            href="https://apps.apple.com/app/id6756442656"
            rel="noopener noreferrer"
          >
            <svg width="24" height="24" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
              <path d="M18.71 19.5c-.83 1.24-1.71 2.45-3.05 2.47-1.34.03-1.77-.79-3.29-.79-1.53 0-2 .77-3.27.82-1.31.05-2.3-1.32-3.14-2.53C4.25 17 2.94 12.45 4.7 9.39c.87-1.52 2.43-2.48 4.12-2.51 1.28-.02 2.5.87 3.29.87.78 0 2.26-1.07 3.81-.91.65.03 2.47.26 3.64 1.98-.09.06-2.17 1.28-2.15 3.81.03 3.02 2.65 4.03 2.68 4.04-.03.07-.42 1.44-1.38 2.83M13 3.5c.73-.83 1.94-1.46 2.94-1.5.13 1.17-.34 2.35-1.04 3.19-.69.85-1.83 1.51-2.95 1.42-.15-1.15.41-2.35 1.05-3.11z"/>
            </svg>
            <span class="store-btn-text">
              <span class="store-btn-kicker">Download on the</span>
              <span class="store-btn-name">App Store (iOS &amp; iPad)</span>
            </span>
          </a>

          <a
            class="store-btn store-btn-secondary"
            href="https://play.google.com/store/apps/details?id=app.shannonchowdhury.pillcount"
            rel="noopener noreferrer"
          >
            <svg width="22" height="22" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
              <path d="M3.609 1.814L13.792 12 3.61 22.186a1.75 1.75 0 0 1-.609-1.33V3.144c0-.517.227-.997.609-1.33zm11.24 11.242l2.976 2.976-10.758 6.135 7.782-9.111zm3.943-2.25l2.313 1.319c.658.375.658 1.375 0 1.75l-2.313 1.319-3.196-3.194 3.196-1.194zM7.067 1.833l10.758 6.135-2.976 2.976L7.067 1.833z"/>
            </svg>
            <span class="store-btn-text">
              <span class="store-btn-kicker">Get it on</span>
              <span class="store-btn-name">Google Play (Android)</span>
            </span>
          </a>
        </div>

        <ul class="hero-facts">
          <li>No hardware counting tray needed</li>
          <li>Zero cloud image uploads</li>
          <li>No account required</li>
        </ul>
      </div>

      <div class="hero-media">
        <div class="device-frame">
          <img
            src="{{ '/assets/images/screen-live.png' | relative_url }}"
            alt="PillCount app counting 73 white tablets in Live mode on a blue pharmacy counting tray"
            width="507"
            height="1100"
          />
          <div class="device-caption">
            <span>Live Mode</span>
            <strong>73 tablets detected</strong>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section class="section" id="workflow">
    <div class="container">
      <div class="section-header">
        <h2>Built for dispensing counters, shelf audits, and home pill checks.</h2>
        <p>
          Switch between real-time pouring, verifiable still captures, and barcode-linked inventory logs without cluttering the camera.
        </p>
      </div>

      <div class="workflow-grid">
        <div class="workflow-tabs" role="tablist" aria-label="PillCount workflow views">
          <button
            class="workflow-tab"
            type="button"
            role="tab"
            id="tab-live"
            aria-selected="true"
            aria-controls="panel-live"
          >
            <span class="workflow-tab-title">
              <span>Live &amp; Photo Counting</span>
              <span class="workflow-tab-tag">Instant</span>
            </span>
            <p>
              Count tablets and capsules in real time as you pour, or snap a still photo with numbered detection circles around every pill. Use Batch mode to combine multiple pours into one running total.
            </p>
          </button>

          <button
            class="workflow-tab"
            type="button"
            role="tab"
            id="tab-lot"
            aria-selected="false"
            aria-controls="panel-lot"
          >
            <span class="workflow-tab-title">
              <span>Barcodes, Lot &amp; Expiry Capture</span>
              <span class="workflow-tab-tag">Inventory</span>
            </span>
            <p>
              Scan medication barcodes or DIN, NPN, and NDC codes via OCR to attach drug names automatically. Record lot numbers and expiration dates with near-expiry alerts.
            </p>
          </button>

          <button
            class="workflow-tab"
            type="button"
            role="tab"
            id="tab-reports"
            aria-selected="false"
            aria-controls="panel-reports"
          >
            <span class="workflow-tab-title">
              <span>Count History &amp; PDF Reports</span>
              <span class="workflow-tab-tag">Audit Ready</span>
            </span>
            <p>
              Keep dated count logs on your device and export clean PDF inventory reports without manual spreadsheets. Appearance-based mix alerts warn you before saving if pills look mismatched.
            </p>
          </button>
        </div>

        <div class="workflow-stage">
          <div class="workflow-panel" id="panel-live" role="tabpanel" aria-labelledby="tab-live">
            <div class="device-frame">
              <img
                src="{{ '/assets/images/screen-live.png' | relative_url }}"
                alt="PillCount Live mode detecting 73 tablets on a pharmacy tray"
                width="507"
                height="1100"
              />
              <div class="device-caption">
                <span>Live &amp; Photo Modes</span>
                <strong>Instant totals</strong>
              </div>
            </div>
          </div>

          <div class="workflow-panel" id="panel-lot" role="tabpanel" aria-labelledby="tab-lot" hidden>
            <div class="device-frame">
              <img
                src="{{ '/assets/images/screen-lot.png' | relative_url }}"
                alt="PillCount inventory list showing medications, counts, and lot or expiry fields"
                width="507"
                height="1100"
              />
              <div class="device-caption">
                <span>Medication Logs</span>
                <strong>Lot &amp; expiry ready</strong>
              </div>
            </div>
          </div>

          <div class="workflow-panel" id="panel-reports" role="tabpanel" aria-labelledby="tab-reports" hidden>
            <div class="device-frame">
              <img
                src="{{ '/assets/images/screen-reports.png' | relative_url }}"
                alt="PillCount Reports screen listing dated pharmacy inventory counts"
                width="507"
                height="1100"
              />
              <div class="device-caption">
                <span>Saved Reports</span>
                <strong>One-tap PDF export</strong>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <section class="section" id="privacy">
    <div class="container">
      <div class="section-header">
        <h2>Private on-device vision. Honest clinical scope.</h2>
        <p>
          Designed for bright fluorescent pharmacy lighting, gloved hands, and strict privacy expectations.
        </p>
      </div>

      <div class="split-grid">
        <div class="panel">
          <h3>What stays on your device</h3>
          <p>
            Every pill count runs locally using on-device computer vision models.
          </p>
          <ul class="check-list">
            <li>Pill photos are never uploaded, stored on servers, or used for remote training.</li>
            <li>Count history and saved inventory reports remain on your device.</li>
            <li>No account creation, login, or email address required to start counting.</li>
            <li>Works reliably even without an active internet connection for core counting.</li>
          </ul>
        </div>

        <div class="panel">
          <h3>Built for pharmacy &amp; clinical speed</h3>
          <p>
            Minimal UI chrome keeps the camera feed front and center during fast-paced workflows.
          </p>
          <ul class="check-list">
            <li>High-contrast dark interface stays readable under harsh overhead lighting.</li>
            <li>Large, one-handed touch targets work smoothly with gloved hands.</li>
            <li>Appearance-based mix detection flags color, shape, or size differences before saving.</li>
            <li>Available across iPhone, iPad, and Android in 74 languages.</li>
          </ul>
        </div>
      </div>

      <div class="disclaimer-note">
        <strong>Medical Disclaimer:</strong> PillCount is an assistive counting and inventory tool intended for pharmacy and counting workflows. It is not a medical device and does not diagnose, treat, cure, or prevent any condition, nor does it identify specific drugs or dosages. Image-based counts are estimates that can be affected by lighting, camera angle, or overlapping pills. Always have final dispensing counts verified by a licensed pharmacist.
      </div>
    </div>
  </section>

  <section class="section" id="pricing">
    <div class="container">
      <div class="section-header">
        <h2>Start free. Upgrade when you need unlimited counts and exports.</h2>
        <p>
          Download PillCount free on iOS or Android, or unlock full pharmacy inventory workflows with a 7-day free trial.
        </p>
      </div>

      <div class="pricing-grid">
        <div class="panel pricing-card">
          <div>
            <h3>Free</h3>
            <p class="pricing-price">$0</p>
            <p class="pricing-sub">No sign-up required</p>
            <ul class="check-list">
              <li>On-device AI pill counting (Live &amp; Photo modes)</li>
              <li>Appearance-based mixed-pill alerts</li>
              <li>Daily counting allowance</li>
            </ul>
          </div>
          <p class="pricing-meta">Available on iPhone, iPad, and Android.</p>
        </div>

        <div class="panel pricing-card pricing-card-featured">
          <div>
            <h3>PillCount Pro</h3>
            <p class="pricing-price">$4.99/mo or $49.99/yr</p>
            <p class="pricing-sub">Includes a 7-day free trial (save 17% on Annual)</p>
            <ul class="check-list">
              <li>Unlimited live counting and photo captures</li>
              <li>Batch counting for large prescription fills</li>
              <li>Full count history and PDF inventory report export</li>
              <li>Lot number, expiration date, and near-expiry alerts</li>
            </ul>
          </div>
          <p class="pricing-meta">
            7-day free trial, then $4.99/month or $49.99/year automatically billed via Apple App Store or Google Play. Cancel anytime.
          </p>
        </div>
      </div>
    </div>
  </section>

  <section class="section" id="faq">
    <div class="container">
      <div class="section-header">
        <h2>Frequently asked questions</h2>
      </div>

      <div class="faq-list">
        <details class="faq-item" open>
          <summary>What is PillCount and who is it for?</summary>
          <p>
            PillCount is an AI-powered pill counting camera app for iPhone, iPad, and Android built for pharmacists, pharmacy technicians, veterinary clinics, and caregivers who want fast, visually verifiable counts without dedicated tray hardware.
          </p>
        </details>

        <details class="faq-item">
          <summary>Does PillCount upload my pill photos to the cloud?</summary>
          <p>
            No. All pill detection and counting runs 100% on-device using local vision models. Images captured for counting are never uploaded, stored on external servers, or shared.
          </p>
        </details>

        <details class="faq-item">
          <summary>Can PillCount detect mixed pills or identify medications?</summary>
          <p>
            PillCount includes appearance-based mixed-pill alerts that flag visual differences in color, shape, or size before you save a count. It does not identify specific drug names or dosages and does not replace pharmacist verification.
          </p>
        </details>

        <details class="faq-item">
          <summary>How do I manage or cancel a subscription?</summary>
          <p>
            Subscriptions are billed through your Apple App Store or Google Play account. On iOS, open Settings, tap your name, then open Subscriptions to change or cancel. Deleting the app does not cancel a subscription.
          </p>
        </details>
      </div>
    </div>
  </section>
</main>

<footer class="site-footer">
  <div class="container footer-grid">
    <div>
      <strong>PillCount</strong> by Shannon Chowdhury<br />
      <span>Support: <a href="mailto:pillcount.support@gmail.com">pillcount.support@gmail.com</a></span>
    </div>

    <nav class="footer-links" aria-label="Footer links">
      <a href="https://apps.apple.com/app/id6756442656" rel="noopener noreferrer">App Store (iOS)</a>
      <a href="https://play.google.com/store/apps/details?id=app.shannonchowdhury.pillcount" rel="noopener noreferrer">Google Play (Android)</a>
      <a href="{{ '/support.html' | relative_url }}">Support</a>
      <a href="{{ '/privacy.html' | relative_url }}">Privacy Policy</a>
      <a href="{{ '/terms.html' | relative_url }}">Terms of Use (EULA)</a>
      <a href="{{ '/acceptable-use.html' | relative_url }}">Acceptable Use</a>
      <a href="{{ '/llms.txt' | relative_url }}">llms.txt</a>
      <a href="{{ '/llms-full.txt' | relative_url }}">llms-full.txt</a>
    </nav>
  </div>
</footer>

<script>
  (function () {
    var tabs = document.querySelectorAll('[role="tab"]');
    var panels = document.querySelectorAll('[role="tabpanel"]');
    tabs.forEach(function (tab) {
      tab.addEventListener('click', function () {
        tabs.forEach(function (t) {
          t.setAttribute('aria-selected', 'false');
        });
        panels.forEach(function (p) {
          p.hidden = true;
        });
        tab.setAttribute('aria-selected', 'true');
        var target = document.getElementById(tab.getAttribute('aria-controls'));
        if (target) target.hidden = false;
      });
    });
  })();
</script>
