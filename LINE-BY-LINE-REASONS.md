# FaceVector frontend — line-by-line reason guide

The original HTML, CSS and JavaScript are kept intact to preserve the supplied interface, page structure, and colour system.
Each source line below is paired with a plain-language reason. Blank lines are included too, so the line numbers match the source files.

> Note: this package contains the browser/frontend portion only. It does not include the Node/MongoDB backend, credentials, or dependencies.
> Local browser features can use the browser's own storage. Login, shared database sync, and other API-dependent features require the original backend to be configured separately.

## `about.html`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `<!DOCTYPE html>` | Declares the document as modern HTML5 so the browser uses standards mode. |
| 2 | `<html lang="en">` | Starts the HTML document and identifies its language. |
| 3 | `<head>` | Starts document metadata, page title, and linked resources. |
| 4 | `<meta charset="utf-8">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 5 | `<meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'self' https://cdn.jsdelivr.net; style-src 'self' https://fonts.googleapis.com; font-src https...` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 6 | `<meta name="referrer" content="no-referrer">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 7 | `<meta name="color-scheme" content="light dark">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 8 | `<meta name="theme-color" content="#ffffff">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 9 | `<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 10 | `<title>About \| FaceVector Attendance</title>` | Sets the page title shown in the browser tab. |
| 11 | `<link rel="preconnect" href="https://fonts.googleapis.com"><link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>` | Loads an external font, stylesheet, icon, or related browser resource. |
| 12 | `<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&display=swap" rel="stylesheet">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 13 | `<link rel="stylesheet" href="css/style.css">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 14 | `<link rel="stylesheet" href="css/assistant.css">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 15 | `<script src="js/theme.js"></script>` | Loads or starts JavaScript that powers page behaviour. |
| 16 | `<link rel="stylesheet" href="css/professional.css">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 17 | `</head>` | Ends the metadata/resource section. |
| 18 | `<body>` | Starts the visible page content. |
| 19 | `<div id="nav"></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 20 | `<main>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 21 | `<h1>About this project</h1>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 22 | `<p class="lead">A face recognition attendance system built on vector embeddings. The camera, the face model and the data store all run in your browser.</p>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 23 | `<div class="grid">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 24 | `  <div class="card"><h2>What is a vector embedding?</h2>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 25 | `    <p>It turns something complex, like a face, into a list of numbers. This system uses 128 numbers per face, for example <code>[0.12, -0.45, 0.78, ...]</code>.</p>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 26 | `    <p>Two photos of the same person give vectors that are close together. Different people give vectors that are far apart.</p></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 27 | `  <div class="card"><h2>Why not compare pixels?</h2>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 28 | `    <p>Light, shadows, angle and image quality change pixel values a lot. The embedding keeps the facial pattern and ignores most of that noise.</p></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 29 | `</div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 30 | `` | Blank line used to separate related code sections and improve readability. |
| 31 | `<h2 class="mt26">How two faces are compared</h2>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 32 | `<div class="grid">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 33 | `  <div class="card"><h3>Euclidean distance (used to decide)</h3>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 34 | `    <div class="formula">d(A,B) = sqrt( sum (a<sub>i</sub> - b<sub>i</sub>)<sup>2</sup> )</div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 35 | `    <p>Straight-line distance between two vectors. Smaller means more similar. A match needs distance below the threshold (default 0.50, adjustable in Admin).</p></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 36 | `  <div class="card"><h3>Cosine similarity (shown for information)</h3>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 37 | `    <div class="formula">cos = (A &middot; B) / (\|A\| \|B\|)</div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 38 | `    <p>Compares the angle between vectors. Close to 1 means very similar direction. The best threshold must be found by testing with your own data.</p></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 39 | `</div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 40 | `` | Blank line used to separate related code sections and improve readability. |
| 41 | `<h2 class="mt26">Attendance flow</h2>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 42 | `<div class="card"><p class="mono">Camera &rarr; detect face &rarr; quality check &rarr; 128-D embedding &rarr; compare with saved vectors &rarr; threshold + margin check &rarr; ...` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 43 | `  <ul class="clean mt12">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 44 | `    <li><b>Quality check:</b> blurry, tiny or dim faces are rejected instead of guessed.</li>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 45 | `    <li><b>Margin check:</b> if two people are almost equally close, the system says "not sure".</li>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 46 | `    <li><b>Two scans in a row:</b> the same person must be matched twice to reduce false positives.</li>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 47 | `    <li><b>2D map:</b> PCA squashes 128 numbers to 2, so you can see the clusters on the <a href="lab.html">2D Lab</a> page.</li>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 48 | `  </ul></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 49 | `` | Blank line used to separate related code sections and improve readability. |
| 50 | `<h2 class="mt26">Technology</h2>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 51 | `<div class="card scroll"><table>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 52 | `  <tr><th>Part</th><th>Used here</th></tr>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 53 | `  <tr><td>Frontend</td><td>HTML, CSS, JavaScript (separate files, linked)</td></tr>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 54 | `  <tr><td>Face model</td><td>face-api.js (detector, landmarks, 128-D recognition net)</td></tr>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 55 | `  <tr><td>Camera</td><td>Browser getUserMedia: laptop webcam, phone front camera or back camera, live in real time</td></tr>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 56 | `  <tr><td>Colours</td><td>Dynamic theme: Auto / Light / Dark, colour schemes and a custom accent colour (js/theme.js)</td></tr>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 57 | `  <tr><td>Security</td><td>Content-Security-Policy, escaped output, validated input, salted PBKDF2 admin password with lock-out</td></tr>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 58 | `  <tr><td>Data store</td><td>Browser localStorage (names, vectors, attendance)</td></tr>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 59 | `  <tr><td>Next step</td><td>Node.js + Express + MongoDB with vector search for many students</td></tr>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 60 | `</table></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 61 | `` | Blank line used to separate related code sections and improve readability. |
| 62 | `<h2 class="mt26">Privacy</h2>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 63 | `<div class="card"><p>Face vectors are personal biometric data. Here they are stored only in this browser and never uploaded. A printed photo or a phone screen can fool simple fa...` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 64 | `</main>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 65 | `<div id="foot"></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 66 | `<script src="js/main.js"></script>` | Loads or starts JavaScript that powers page behaviour. |
| 67 | `<script src="js/assistant-core.js"></script><script src="js/assistant.js"></script>` | Loads or starts JavaScript that powers page behaviour. |
| 68 | `</body></html>` | Ends the visible page content. |

## `admin-dashboard.html`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `<!doctype html>` | Declares document information for the browser. |
| 2 | `<html lang="en"><head><meta charset="utf-8"><meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'self' https://cdn.jsdelivr.net https://unpkg.com;...` | Starts the HTML document and identifies its language. |
| 3 | `<script src="js/theme.js"></script></head>` | Loads or starts JavaScript that powers page behaviour. |
| 4 | `<body><div id="nav"></div><main><header><a href="index.html">FaceVector</a><span id="clock"></span><button data-logout>Logout</button></header><h1>Admin Dashboard</h1><p id="not...` | Starts the visible page content. |
| 5 | `<nav class="admin-tabs" aria-label="Admin dashboard tabs" role="tablist">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 6 | `<button type="button" class="admin-tab is-active" role="tab" aria-selected="true" aria-controls="panel-overview" data-tab="overview">Overview</button>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 7 | `<button type="button" class="admin-tab" role="tab" aria-selected="false" aria-controls="panel-students" data-tab="students">Students</button>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 8 | `<button type="button" class="admin-tab" role="tab" aria-selected="false" aria-controls="panel-staff" data-tab="staff">Staff</button>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 9 | `<button type="button" class="admin-tab" role="tab" aria-selected="false" aria-controls="panel-campus" data-tab="campus">Campus & GPS</button>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 10 | `<button type="button" class="admin-tab" role="tab" aria-selected="false" aria-controls="panel-attendance" data-tab="attendance">Attendance</button>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 11 | `<button type="button" class="admin-tab" role="tab" aria-selected="false" aria-controls="panel-audit" data-tab="audit">Audit Logs</button>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 12 | `<button type="button" class="admin-tab" role="tab" aria-selected="false" aria-controls="panel-tools" data-tab="tools">More Tools</button>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 13 | `<button type="button" class="admin-tab" role="tab" aria-selected="false" aria-controls="panel-system" data-tab="system">System Status</button>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 14 | `</nav>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 15 | `<section id="panel-overview" class="admin-tab-panel" data-panel="overview"><section id="stats" class="portal-grid"></section>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 16 | `<section class="card"><h2>Admin quick tools</h2>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 17 | `<div class="row">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 18 | `<button type="button" id="refreshAdmin">Refresh dashboard</button>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 19 | `<button type="button" id="exportRoster" class="btn alt">Export student roster CSV</button>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 20 | `<button type="button" id="deactivateAllStudents" class="btn danger">Clear all registered students</button>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 21 | `</div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 22 | `<p class="muted">Clear all will deactivate every active student and remove their saved face templates. Historical attendance and audit records are retained.</p>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 23 | `</section></section>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 24 | `<section id="panel-students" class="admin-tab-panel" data-panel="students" hidden>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 25 | `<section class="card"><h2>Student roster</h2><form id="studentForm"><div class="portal-grid"><label>Name<input name="name" required maxlength="80"></label><label>Roll number<inp...` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 26 | `<section id="panel-staff" class="admin-tab-panel" data-panel="staff" hidden>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 27 | `<section class="card"><h2>Create staff account</h2><form id="userForm"><label>Name<input name="name" required maxlength="80"></label><label>Email<input name="email" type="email"...` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 28 | `<section id="panel-campus" class="admin-tab-panel" data-panel="campus" hidden>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 29 | `<section class="card"><h2>Campus geofence</h2><p id="geofenceState">Loading saved campus boundary…</p><form id="geofenceForm"><label>Campus name<input name="name" maxlength="100...` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 30 | `<section id="panel-attendance" class="admin-tab-panel" data-panel="attendance" hidden>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 31 | `<section class="card"><h2>Today's server attendance</h2><div class="scroll"><table><thead><tr><th>Student</th><th>Roll</th><th>Class/session</th><th>Check-in</th><th>Method</th>...` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 32 | `<section id="panel-audit" class="admin-tab-panel" data-panel="audit" hidden><section class="card"><h2>Recent audit events</h2><div class="scroll"><table><thead><tr><th>When</th>...` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 33 | `<section id="panel-tools" class="admin-tab-panel" data-panel="tools" hidden>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 34 | `<section class="card"><h2>More working tools</h2><div class="grid sm">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 35 | `<a class="card" href="records.html"><h3>Attendance reports</h3><p>Review records and export reports.</p></a>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 36 | `<a class="card" href="live-monitoring.html"><h3>Live monitoring</h3><p>Open the live attendance monitoring view.</p></a>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 37 | `<a class="card" href="gps-monitoring.html"><h3>GPS monitoring</h3><p>Review location verification status.</p></a>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 38 | `<a class="card" href="security-alerts.html"><h3>GUARDGEN alerts</h3><p>Review and manage security alerts.</p></a>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 39 | `<a class="card" href="admin.html"><h3>Admin settings</h3><p>Open the additional admin control panel.</p></a>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 40 | `<a class="card" href="lab.html"><h3>Face vector lab</h3><p>Explore the vector visualisation.</p></a>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 41 | `<a class="card" href="teacher-dashboard.html"><h3>Teacher portal</h3><p>Open teacher session and class workflows.</p></a>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 42 | `<a class="card" href="guard-dashboard.html"><h3>Guard portal</h3><p>Open guard response workflow.</p></a>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 43 | `</div></section></section>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 44 | `<section id="panel-system" class="admin-tab-panel" data-panel="system" hidden>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 45 | `<section class="card"><h2>System status</h2><p>Check whether the website API and database are reachable.</p>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 46 | `<button type="button" id="checkSystemStatus">Check connection</button><p id="systemStatus" role="status" aria-live="polite">Not checked yet.</p>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 47 | `<p><a href="TESTING.md">Open testing guide</a> · <a href="README.md">Project documentation</a></p>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 48 | `</section></section></main><script src="js/main.js"></script><script src="js/config.js"></script><script src="public/app.js"></script><script src="public/admin-dashboard.js"></s...` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |

## `admin-login.html`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `<!doctype html>` | Declares document information for the browser. |
| 2 | `<html lang="en">` | Starts the HTML document and identifies its language. |
| 3 | `<head>` | Starts document metadata, page title, and linked resources. |
| 4 | `  <meta charset="utf-8">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 5 | `  <meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'self' https://cdn.jsdelivr.net https://unpkg.com; style-src 'self' https://fonts.googleapis...` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 6 | `  <meta name="viewport" content="width=device-width,initial-scale=1">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 7 | `  <meta name="theme-color" content="#102b35">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 8 | `  <link rel="preconnect" href="https://fonts.googleapis.com">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 9 | `  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>` | Loads an external font, stylesheet, icon, or related browser resource. |
| 10 | `  <link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&display=swap" rel="stylesheet">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 11 | `  <title>Administrator Login \| FaceVector</title>` | Sets the page title shown in the browser tab. |
| 12 | `  <link rel="stylesheet" href="css/style.css">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 13 | `  <link rel="stylesheet" href="css/portal.css">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 14 | `  <link rel="stylesheet" href="css/professional.css">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 15 | `  <script src="js/theme.js"></script>` | Loads or starts JavaScript that powers page behaviour. |
| 16 | `</head>` | Ends the metadata/resource section. |
| 17 | `<body>` | Starts the visible page content. |
| 18 | `  <div id="nav"></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 19 | `  <main class="portal portal-auth">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 20 | `    <a class="portal-back" href="index.html">← Back to FaceVector</a>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 21 | `    <section class="auth-panel">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 22 | `      <div class="auth-mark" aria-hidden="true">FV</div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 23 | `      <p class="auth-eyebrow">FACEVECTOR · SECURE PORTAL</p>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 24 | `      <h1>Administrator sign in</h1>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 25 | `      <p class="auth-description">Manage your campus, staff accounts, student roster and attendance.</p>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 26 | `      <form id="loginForm">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 27 | `        <label for="email">Institutional email</label>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 28 | `        <input id="email" name="email" type="email" autocomplete="username" maxlength="254" placeholder="you@institution.edu" required>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 29 | `        <label for="password">Password</label>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 30 | `        <div class="password-wrap">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 31 | `          <input id="password" name="password" type="password" autocomplete="current-password" maxlength="200" placeholder="Enter your password" required>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 32 | `          <button class="password-toggle" type="button" id="togglePassword" aria-label="Show password" aria-pressed="false">Show</button>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 33 | `        </div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 34 | `        <button class="auth-submit" type="submit" data-login="admin">Sign in as Administrator</button>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 35 | `      </form>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 36 | `      <p id="notice" class="auth-notice" role="status" aria-live="polite"></p>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 37 | `      <p class="auth-footnote">Accounts are issued by your institution's administrator. For first-time administrator setup, follow the one-time bootstrap instructions in README....` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 38 | `    </section>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 39 | `    <nav class="auth-switch" aria-label="Other portals">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 40 | `      <span>Other portals:</span>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 41 | `      <a href="teacher-login.html">Teacher</a>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 42 | `      <a href="admin-login.html">Admin</a>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 43 | `      <a href="guard-login.html">Guard</a>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 44 | `    </nav>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 45 | `  </main>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 46 | `  <script src="js/main.js"></script>` | Loads or starts JavaScript that powers page behaviour. |
| 47 | `  <script src="js/config.js"></script><script src="public/app.js"></script>` | Loads or starts JavaScript that powers page behaviour. |
| 48 | `</body>` | Ends the visible page content. |
| 49 | `</html>` | Closes the root HTML document. |

## `admin.html`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `<!DOCTYPE html>` | Declares the document as modern HTML5 so the browser uses standards mode. |
| 2 | `<html lang="en">` | Starts the HTML document and identifies its language. |
| 3 | `<head>` | Starts document metadata, page title, and linked resources. |
| 4 | `<meta charset="utf-8">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 5 | `<meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'self' https://cdn.jsdelivr.net; style-src 'self' https://fonts.googleapis.com; font-src https...` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 6 | `<meta name="referrer" content="no-referrer">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 7 | `<meta name="color-scheme" content="light dark">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 8 | `<meta name="theme-color" content="#ffffff">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 9 | `<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 10 | `<title>Admin \| FaceVector Attendance</title>` | Sets the page title shown in the browser tab. |
| 11 | `<link rel="preconnect" href="https://fonts.googleapis.com"><link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>` | Loads an external font, stylesheet, icon, or related browser resource. |
| 12 | `<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&display=swap" rel="stylesheet">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 13 | `<link rel="stylesheet" href="css/style.css">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 14 | `<link rel="stylesheet" href="css/assistant.css">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 15 | `<script src="js/theme.js"></script>` | Loads or starts JavaScript that powers page behaviour. |
| 16 | `<link rel="stylesheet" href="css/professional.css">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 17 | `</head>` | Ends the metadata/resource section. |
| 18 | `<body>` | Starts the visible page content. |
| 19 | `<div id="nav"></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 20 | `<main>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 21 | `<h1>Admin</h1>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 22 | `<div class="card mw420" id="setup" hidden>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 23 | `  <h2>Create admin password</h2>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 24 | `  <p class="muted fs9">First time on this device. Choose a password you will remember: at least 8 characters with letters and numbers.</p>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 25 | `  <form id="setupForm" autocomplete="off">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 26 | `    <label for="sp1">New password</label><input type="password" id="sp1" autocomplete="new-password" minlength="8" maxlength="128" required>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 27 | `    <label for="sp2">Repeat password</label><input type="password" id="sp2" autocomplete="new-password" minlength="8" maxlength="128" required>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 28 | `    <div class="row"><button class="btn" type="submit">Create password</button></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 29 | `    <div id="setupMsg" role="status"></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 30 | `  </form>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 31 | `</div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 32 | `` | Blank line used to separate related code sections and improve readability. |
| 33 | `<div class="card mw420" id="gate" hidden>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 34 | `  <h2>Admin login</h2>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 35 | `  <form id="loginForm">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 36 | `    <label for="pw">Password</label><input type="password" id="pw" autocomplete="current-password" maxlength="128" required>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 37 | `    <div class="row"><button class="btn" type="submit">Log in</button><button class="btn alt" type="button" id="forgot">Forgot password</button></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 38 | `    <div id="loginMsg" role="status"></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 39 | `    <p class="muted mt12 fs9">The password is stored only as a salted hash. After 5 wrong tries the login locks for 5 minutes. You are logged out after 15 minutes without activi...` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 40 | `  </form>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 41 | `</div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 42 | `` | Blank line used to separate related code sections and improve readability. |
| 43 | `<div id="panel" hidden>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 44 | `  <div class="row mt0"><button class="btn alt" id="logout">Log out</button></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 45 | `  <div class="stats">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 46 | `    <div class="card stat"><b id="a1">0</b><span>Students</span></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 47 | `    <div class="card stat"><b id="a2">0</b><span>Attendance records</span></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 48 | `    <div class="card stat"><b id="a3">0</b><span>Days recorded</span></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 49 | `  </div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 50 | `  <div class="card"><h2>Manage students</h2>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 51 | `    <div class="scroll"><table><thead><tr><th>Name</th><th>Roll</th><th>Class</th><th>Samples</th><th></th></tr></thead><tbody id="plist"></tbody></table></div></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 52 | `` | Blank line used to separate related code sections and improve readability. |
| 53 | `  <div class="grid mt14">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 54 | `    <div class="card"><h2>Recognition settings</h2>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 55 | `      <label for="thr">Distance threshold: <b id="thrv"></b></label><input type="range" id="thr" min="0.30" max="0.80" step="0.01">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 56 | `      <p class="muted fs9">Lower = stricter (fewer false matches, more rejects). Higher = looser.</p>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 57 | `      <label for="mar">Margin between best and 2nd person: <b id="marv"></b></label><input type="range" id="mar" min="0" max="0.20" step="0.01">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 58 | `      <div class="row"><button class="btn" id="saveSet">Save settings</button></div></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 59 | `    <div class="card"><h2>Change password</h2>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 60 | `      <form id="passForm"><label for="cp">Current password</label><input type="password" id="cp" autocomplete="current-password" maxlength="128" required>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 61 | `      <label for="np">New password</label><input type="password" id="np" autocomplete="new-password" minlength="8" maxlength="128" required>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 62 | `      <div class="row"><button class="btn" type="submit">Change</button></div><div id="passMsg" role="status"></div></form></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 63 | `    <div class="card"><h2>Backup</h2>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 64 | `      <p class="muted">Save all students, face vectors and records to a file, or restore from one.</p>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 65 | `      <div class="row"><button class="btn" id="export">Export backup</button></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 66 | `      <label for="import">Import backup (.json)</label><input type="file" id="import" accept="application/json"></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 67 | `    <div class="card"><h2>Danger zone</h2>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 68 | `      <div class="row"><button class="btn danger" id="clearLogs">Delete all records</button><button class="btn danger" id="clearAll">Delete everything</button></div></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 69 | `  </div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 70 | `</div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 71 | `</main>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 72 | `<div id="foot"></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 73 | `<script src="js/main.js"></script>` | Loads or starts JavaScript that powers page behaviour. |
| 74 | `<script src="js/admin.js"></script><script src="js/assistant-core.js"></script><script src="js/assistant.js"></script>` | Loads or starts JavaScript that powers page behaviour. |
| 75 | `</body></html>` | Ends the visible page content. |

## `attendance-security.html`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `<!doctype html>` | Declares document information for the browser. |
| 2 | `<html lang="en"><head><meta charset="utf-8"><meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'self'; style-src 'self' https://fonts.googleapis....` | Starts the HTML document and identifies its language. |

## `attendance.html`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `<!DOCTYPE html>` | Declares the document as modern HTML5 so the browser uses standards mode. |
| 2 | `<html lang="en">` | Starts the HTML document and identifies its language. |
| 3 | `<head>` | Starts document metadata, page title, and linked resources. |
| 4 | `<meta charset="utf-8">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 5 | `<meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'self' https://cdn.jsdelivr.net; style-src 'self' https://fonts.googleapis.com; font-src 'self...` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 6 | `<meta name="referrer" content="no-referrer"><meta name="color-scheme" content="light dark">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 7 | `<meta name="theme-color" content="#ffffff">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 8 | `<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 9 | `<title>Teacher Attendance \| FaceVector</title>` | Sets the page title shown in the browser tab. |
| 10 | `<link rel="preconnect" href="https://fonts.googleapis.com"><link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>` | Loads an external font, stylesheet, icon, or related browser resource. |
| 11 | `<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&display=swap" rel="stylesheet">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 12 | `<link rel="stylesheet" href="css/style.css"><link rel="stylesheet" href="css/assistant.css">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 13 | `<script src="js/theme.js"></script><link rel="stylesheet" href="css/professional.css">` | Loads or starts JavaScript that powers page behaviour. |
| 14 | `</head>` | Ends the metadata/resource section. |
| 15 | `<body>` | Starts the visible page content. |
| 16 | `<div id="nav"></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 17 | `<main class="teacher-attendance">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 18 | `  <section class="attendance-hero">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 19 | `    <div><span class="att-kicker">TEACHER WORKSPACE</span><h1>Student attendance</h1>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 20 | `    <p class="lead">You are signed in once on this device. Pick or start a class session, press Start class scan, allow the camera and location, and every enrolled face the came...` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 21 | `    <div class="teacher-only"><span></span> Teacher access only</div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 22 | `  </section>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 23 | `  <section class="att-steps" aria-label="Attendance steps">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 24 | `    <div><b>01</b><span><strong>Select class</strong><small>Choose an open session</small></span></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 25 | `    <div><b>02</b><span><strong>Allow location</strong><small>Verify campus GPS</small></span></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 26 | `    <div><b>03</b><span><strong>Scan students</strong><small>Keep faces visible</small></span></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 27 | `  </section>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 28 | `  <section class="att-summary" aria-label="Attendance summary">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 29 | `    <article><span>Marked today</span><strong id="present">0 / 0</strong><small>Verified attendance records</small></article>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 30 | `    <article><span>Scanner</span><strong id="cameraMetric">READY</strong><small>Camera starts after session selection</small></article>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 31 | `    <article><span>Verification</span><strong>FACE + GPS</strong><small>Server checks class roster and location</small></article>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 32 | `  </section>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 33 | `  <div class="att-columns">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 34 | `    <section class="card att-scanner">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 35 | `      <div class="att-card-head"><div><span class="att-kicker">LIVE SCANNER</span><h2>Classroom camera</h2></div><span class="att-live" id="scanState">● CAMERA OFF</span></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 36 | `      <div class="att-fields">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 37 | `        <div><label for="serverSession">Class / attendance session</label><select id="serverSession"><option value="">Checking your open sessions…</option></select></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 38 | `        <div class="row"><button class="btn alt" id="endSession" type="button" disabled>End selected session</button></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 39 | `      </div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 40 | `      <div class="att-fields" id="newSessionBox" hidden>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 41 | `        <div><label for="newClass">Start a new session for class</label><select id="newClass"><option value="">Choose your class…</option></select></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 42 | `        <div><label for="newLabel">Session label (optional)</label><input id="newLabel" placeholder="e.g. Period 1" autocomplete="off" maxlength="80"></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 43 | `        <div class="row"><button class="btn" id="newSession" type="button">Start new session</button></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 44 | `      </div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 45 | `      <div id="serverAttendance" class="att-gps" hidden>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 46 | `        <div><span class="att-gps-icon">⌖</span><span><strong>Campus location verification</strong><small id="attendanceGpsStatus">GPS has not been shared.</small></span></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 47 | `        <button class="btn alt" id="enableAttendanceGps" type="button">Enable GPS</button>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 48 | `      </div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 49 | `      <p class="att-note">Your camera stays on this device for face matching. Verified attendance and the GPS fix are submitted to the server; raw video is not uploaded.</p>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 50 | `      <div class="cam att-camera"><video id="video" playsinline muted></video><canvas id="overlay"></canvas><div class="ph">Camera is off<br><small>Select a class, then start sc...` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 51 | `      <div class="row att-camera-actions"><button class="btn" id="start">Start class scan</button><button class="btn alt" id="flip" disabled>Switch camera</button><select id="ca...` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 52 | `      <div class="status" id="status" role="status" aria-live="polite">Checking teacher access…</div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 53 | `      <p class="muted att-batch" id="batchStatus" aria-live="polite">Waiting for teacher verification.</p>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 54 | `      <div class="result" id="result"><span class="muted">Recognition results will appear here.</span></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 55 | `    </section>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 56 | `    <section class="card att-records">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 57 | `      <div class="att-card-head"><div><span class="att-kicker">TODAY'S CHECK-INS</span><h2>Attendance records</h2></div><span class="att-count">LIVE</span></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 58 | `      <p class="muted att-record-intro">Students successfully verified in this attendance session appear here.</p>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 59 | `      <div class="scroll"><table><thead><tr><th>Student</th><th>Roll number</th><th>Session</th><th>Time</th></tr></thead><tbody id="list"><tr><td colspan="4">No attendance reco...` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 60 | `      <div class="att-links"><a class="btn alt" href="records.html">View all records</a><a class="btn alt" href="teacher-dashboard.html">Teacher dashboard</a></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 61 | `      <div class="att-guidance"><strong>Need help?</strong><p>If a face is not confidently matched, attendance is not recorded. Improve lighting, ask the student to face the cam...` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 62 | `    </section>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 63 | `  </div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 64 | `</main>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 65 | `<div id="foot"></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 66 | `<script src="js/main.js"></script><script src="js/config.js"></script><script src="public/app.js"></script>` | Loads or starts JavaScript that powers page behaviour. |
| 67 | `<script src="https://cdn.jsdelivr.net/npm/@vladmandic/face-api@1.7.13/dist/face-api.js" crossorigin="anonymous"></script>` | Loads or starts JavaScript that powers page behaviour. |
| 68 | `<script src="js/face.js"></script><script src="js/attendance.js"></script><script src="js/assistant-core.js"></script><script src="js/assistant.js"></script>` | Loads or starts JavaScript that powers page behaviour. |
| 69 | `</body></html>` | Ends the visible page content. |

## `contact.html`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `<!DOCTYPE html>` | Declares the document as modern HTML5 so the browser uses standards mode. |
| 2 | `<html lang="en">` | Starts the HTML document and identifies its language. |
| 3 | `<head>` | Starts document metadata, page title, and linked resources. |
| 4 | `<meta charset="utf-8">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 5 | `<meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'self' https://cdn.jsdelivr.net; style-src 'self' https://fonts.googleapis.com; font-src https...` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 6 | `<meta name="referrer" content="no-referrer">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 7 | `<meta name="color-scheme" content="light dark">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 8 | `<meta name="theme-color" content="#ffffff">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 9 | `<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 10 | `<title>Contact \| FaceVector Attendance</title>` | Sets the page title shown in the browser tab. |
| 11 | `<link rel="preconnect" href="https://fonts.googleapis.com"><link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>` | Loads an external font, stylesheet, icon, or related browser resource. |
| 12 | `<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&display=swap" rel="stylesheet">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 13 | `<link rel="stylesheet" href="css/style.css">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 14 | `<link rel="stylesheet" href="css/assistant.css">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 15 | `<script src="js/theme.js"></script>` | Loads or starts JavaScript that powers page behaviour. |
| 16 | `<link rel="stylesheet" href="css/professional.css">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 17 | `</head>` | Ends the metadata/resource section. |
| 18 | `<body>` | Starts the visible page content. |
| 19 | `<div id="nav"></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 20 | `<main>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 21 | `<h1>Contact and help</h1>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 22 | `<p class="lead">Project information and quick fixes for common problems.</p>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 23 | `<div class="grid">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 24 | `  <div class="card"><h2>Project team</h2>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 25 | `    <p><b>Project:</b> AI Face Recognition Attendance System (Vector Embedding)</p>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 26 | `    <p>This is a browser-based project for learning about face embeddings and attendance workflows.</p>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 27 | `    <p><b>Support:</b> Use the troubleshooting guide on this page or review the setup and privacy notes in <code>README.md</code>.</p>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 28 | `    <p>To add team or college contact details, edit this section with your own verified information before publishing.</p></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 29 | `  <div class="card"><h2>Pages</h2>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 30 | `    <ul class="clean"><li><a href="index.html">Home</a></li><li><a href="register.html">Register face</a></li><li><a href="attendance.html">Take attendance</a></li><li><a href="...` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 31 | `</div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 32 | `<h2 class="mt26">Troubleshooting</h2>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 33 | `<div class="card">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 34 | `  <details><summary>The camera does not open</summary><p>Allow camera access in the browser address bar. The page must be opened with <code>https://</code> or <code>localhost</c...` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 35 | `  <details><summary>"Could not load the face models"</summary><p>The face models download from the internet the first time. Check your connection and reload the page.</p></details>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 36 | `  <details><summary>It does not recognise me</summary><p>Use good front light, face the camera and stay close. Register again with 5 clear samples. You can raise the threshold s...` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 37 | `  <details><summary>It marks the wrong person</summary><p>Lower the threshold or raise the margin in Admin, and register each person with more varied samples.</p></details>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 38 | `  <details><summary>The camera opens the wrong side on my phone</summary><p>Press <b>Switch camera</b> to toggle between the front and back camera. On a laptop with more than on...` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 39 | `  <details><summary>I forgot the admin password</summary><p>On the Admin page press <b>Forgot password</b>. This clears all data on this device (the password cannot be recovered...` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 40 | `  <details><summary>My data disappeared</summary><p>Data is saved in this browser only. Clearing browser data or using a different browser or device removes it. Use Admin &rarr;...` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 41 | `</div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 42 | `</main>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 43 | `<div id="foot"></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 44 | `<script src="js/main.js"></script>` | Loads or starts JavaScript that powers page behaviour. |
| 45 | `<script src="js/assistant-core.js"></script><script src="js/assistant.js"></script>` | Loads or starts JavaScript that powers page behaviour. |
| 46 | `</body></html>` | Ends the visible page content. |

## `css/assistant.css`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `/* FaceVector AI assistant. Uses the site's theme variables (--card, --ink, --accent ...) so it follows` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 2 | `   Auto / Light / Dark and every colour scheme from js/theme.js. No inline styles (strict CSP). */` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 3 | `.fvai{--fvai-gap:16px;font-family:inherit;color:var(--ink)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 4 | `.fvai *{box-sizing:border-box}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 5 | `` | Blank line used to separate related code sections and improve readability. |
| 6 | `/* ---- floating button ---- */` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 7 | `.fvai-fab{position:fixed;z-index:50;right:calc(var(--fvai-gap) + env(safe-area-inset-right,0px));bottom:calc(var(--fvai-gap) + env(safe-area-inset-bottom,0px));` | Starts a selector rule; the declarations inside it style the matching page elements. |
| 8 | `  display:flex;align-items:center;gap:8px;min-height:56px;min-width:56px;padding:0 16px 0 14px;border:0;border-radius:99px;cursor:pointer;font:inherit;font-weight:600;` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 9 | `  background:var(--accent);color:var(--on-accent);box-shadow:var(--shadow);touch-action:manipulation;animation:fvai-bob 4s ease-in-out infinite}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 10 | `.fvai-fab:hover{filter:brightness(1.08)}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 11 | `.fvai-fab:focus-visible,.fvai button:focus-visible,.fvai textarea:focus-visible,.fvai a:focus-visible{outline:3px solid var(--accent);outline-offset:2px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 12 | `.fvai-fab svg{width:26px;height:26px;flex:none}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 13 | `.fvai-fab .fvai-dot{position:absolute;top:8px;right:10px;width:10px;height:10px;border-radius:50%;background:var(--ok);border:2px solid var(--card)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 14 | `@keyframes fvai-bob{0%,100%{transform:translateY(0)}50%{transform:translateY(-3px)}}` | Defines a CSS rule group such as a media query or keyframes animation. |
| 15 | `@media(max-width:520px){.fvai-fab .fvai-fablabel{display:none}.fvai-fab{padding:0 14px}}` | Starts responsive styling that applies only when the stated screen condition is met. |
| 16 | `@media(prefers-reduced-motion:reduce){.fvai-fab,.fvai-listen i,.fvai-typing i{animation:none}}` | Starts responsive styling that applies only when the stated screen condition is met. |
| 17 | `.fvai[data-state=open] .fvai-fab,.fvai[data-state=max] .fvai-fab,.fvai[data-state=min] .fvai-fab{display:none}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 18 | `` | Blank line used to separate related code sections and improve readability. |
| 19 | `/* ---- panel ---- */` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 20 | `.fvai-panel{position:fixed;z-index:51;right:calc(var(--fvai-gap) + env(safe-area-inset-right,0px));bottom:calc(var(--fvai-gap) + env(safe-area-inset-bottom,0px));` | Starts a selector rule; the declarations inside it style the matching page elements. |
| 21 | `  width:min(400px,calc(100vw - 2 * var(--fvai-gap)));height:min(580px,calc(100dvh - 90px - env(safe-area-inset-top,0px)));display:none;flex-direction:column;` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 22 | `  background:var(--card);color:var(--ink);border:1px solid var(--line);border-radius:16px;box-shadow:var(--shadow);overflow:hidden}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 23 | `.fvai[data-state=open] .fvai-panel,.fvai[data-state=max] .fvai-panel,.fvai[data-state=min] .fvai-panel{display:flex}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 24 | `.fvai[data-state=max] .fvai-panel{width:min(780px,calc(100vw - 2 * var(--fvai-gap)));height:calc(100dvh - 90px - env(safe-area-inset-top,0px))}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 25 | `.fvai[data-state=min] .fvai-panel{height:auto}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 26 | `.fvai[data-state=min] .fvai-body,.fvai[data-state=min] .fvai-foot,.fvai[data-state=min] .fvai-sub{display:none}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 27 | `@media(max-width:520px){.fvai{--fvai-gap:8px}.fvai-panel{width:calc(100vw - 16px);height:min(78dvh,calc(100dvh - 80px))}.fvai[data-state=max] .fvai-panel{width:calc(100vw - 16px...` | Starts responsive styling that applies only when the stated screen condition is met. |
| 28 | `` | Blank line used to separate related code sections and improve readability. |
| 29 | `.fvai-head{display:flex;align-items:center;gap:6px;padding:10px 10px 10px 14px;background:var(--accent);color:var(--on-accent)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 30 | `.fvai-head h2{font-size:1rem;margin:0;margin-right:auto;display:flex;align-items:center;gap:8px;line-height:1.2}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 31 | `.fvai-head h2 small{display:block;font-weight:400;font-size:.72rem;opacity:.9}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 32 | `.fvai-head svg{width:22px;height:22px;flex:none}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 33 | `.fvai-ib{display:grid;place-items:center;width:36px;height:36px;border:0;border-radius:8px;background:transparent;color:inherit;cursor:pointer;touch-action:manipulation}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 34 | `.fvai-ib:hover{background:rgba(127,127,127,.28)}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 35 | `.fvai-ib svg{width:20px;height:20px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 36 | `.fvai-ib[aria-pressed=true]{background:rgba(127,127,127,.38)}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 37 | `.fvai-head .fvai-ib:focus-visible{outline-color:var(--on-accent)}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 38 | `` | Blank line used to separate related code sections and improve readability. |
| 39 | `.fvai-sub{display:flex;gap:6px;align-items:center;flex-wrap:wrap;padding:6px 10px;border-bottom:1px solid var(--line);background:var(--accent-soft);font-size:.82rem}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 40 | `.fvai-sub label{display:inline-flex;align-items:center;gap:6px;margin:0;font-weight:600}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 41 | `.fvai-sub select{width:auto;padding:3px 6px;font-size:.85rem;min-height:30px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 42 | `.fvai-tab{border:0;background:transparent;color:var(--accent);font:inherit;font-weight:600;padding:5px 10px;border-radius:6px;cursor:pointer;min-height:32px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 43 | `.fvai-tab[aria-selected=true]{background:var(--accent);color:var(--on-accent)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 44 | `.fvai-badge{margin-left:auto;font-size:.75rem;padding:2px 8px;border-radius:99px;background:var(--card);border:1px solid var(--line);color:var(--muted)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 45 | `` | Blank line used to separate related code sections and improve readability. |
| 46 | `.fvai-body{flex:1;min-height:0;display:flex;flex-direction:column}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 47 | `.fvai-log,.fvai-sec{flex:1;min-height:0;overflow-y:auto;padding:12px;display:flex;flex-direction:column;gap:10px;overscroll-behavior:contain}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 48 | `.fvai-msg{max-width:92%;padding:9px 12px;border-radius:12px;font-size:.95rem;line-height:1.45;word-break:break-word;white-space:pre-wrap}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 49 | `.fvai-msg.bot{align-self:flex-start;background:var(--accent-soft);border-bottom-left-radius:4px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 50 | `.fvai-msg.user{align-self:flex-end;background:var(--accent);color:var(--on-accent);border-bottom-right-radius:4px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 51 | `.fvai-msg.err{background:var(--bad-soft);color:var(--bad)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 52 | `.fvai-msg.ok{background:var(--ok-soft);color:var(--ok)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 53 | `.fvai-msg.warn{background:var(--warn-soft);color:var(--warn)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 54 | `.fvai-msg b{font-weight:700}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 55 | `.fvai-msg ol{margin:6px 0 0 1.2em;padding:0;white-space:normal}.fvai-msg li{margin:3px 0}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 56 | `.fvai-msg .fvai-note{display:block;margin-top:6px;font-size:.85rem;opacity:.92}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 57 | `.fvai-acts{display:flex;gap:6px;flex-wrap:wrap;margin-top:8px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 58 | `.fvai-act{border:1px solid var(--accent);background:var(--card);color:var(--accent);font:inherit;font-size:.85rem;border-radius:99px;padding:5px 12px;cursor:pointer;min-height:3...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 59 | `.fvai-act:hover{background:var(--accent);color:var(--on-accent)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 60 | `.fvai-act.danger{border-color:var(--bad);color:var(--bad)}.fvai-act.danger:hover{background:var(--bad);color:#fff}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 61 | `.fvai-act:disabled{opacity:.5;cursor:not-allowed}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 62 | `.fvai-res{display:block;width:100%;text-align:left;border:1px solid var(--line);background:var(--card);color:var(--ink);font:inherit;border-radius:10px;padding:8px 10px;margin-t...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 63 | `.fvai-res:hover{border-color:var(--accent)}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 64 | `.fvai-res b{display:block}.fvai-res span{font-size:.85rem;color:var(--muted)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 65 | `.fvai-res em{font-style:normal;font-size:.72rem;color:var(--accent);text-transform:uppercase;letter-spacing:.04em}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 66 | `.fvai-typing{align-self:flex-start;display:flex;gap:4px;padding:10px 12px;background:var(--accent-soft);border-radius:12px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 67 | `.fvai-typing i{width:7px;height:7px;border-radius:50%;background:var(--accent);animation:fvai-blink 1s infinite}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 68 | `.fvai-typing i:nth-child(2){animation-delay:.15s}.fvai-typing i:nth-child(3){animation-delay:.3s}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 69 | `@keyframes fvai-blink{50%{opacity:.25}}` | Defines a CSS rule group such as a media query or keyframes animation. |
| 70 | `` | Blank line used to separate related code sections and improve readability. |
| 71 | `.fvai-chips{display:flex;gap:6px;overflow-x:auto;padding:6px 10px;border-top:1px solid var(--line);scrollbar-width:thin;flex:none}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 72 | `.fvai-chip{flex:none;border:1px solid var(--line);background:var(--card);color:var(--ink);font:inherit;font-size:.82rem;border-radius:99px;padding:5px 12px;cursor:pointer;min-he...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 73 | `.fvai-chip:hover{border-color:var(--accent);color:var(--accent)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 74 | `` | Blank line used to separate related code sections and improve readability. |
| 75 | `.fvai-listen{display:flex;align-items:center;gap:8px;padding:6px 12px;background:var(--bad-soft);color:var(--bad);font-size:.85rem;border-top:1px solid var(--line);flex:none}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 76 | `.fvai-listen i{width:10px;height:10px;border-radius:50%;background:var(--bad);animation:fvai-blink 1s infinite}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 77 | `.fvai-listen button{margin-left:auto}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 78 | `` | Blank line used to separate related code sections and improve readability. |
| 79 | `.fvai-foot{display:flex;gap:6px;align-items:flex-end;padding:8px 10px calc(8px + env(safe-area-inset-bottom,0px) * 0);border-top:1px solid var(--line);flex:none}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 80 | `.fvai-foot textarea{flex:1;min-width:0;resize:none;border:1px solid var(--line);border-radius:10px;padding:9px 10px;font:inherit;font-size:max(16px,1rem);background:var(--field)...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 81 | `.fvai-send,.fvai-mic{flex:none;width:42px;height:42px;border:0;border-radius:10px;cursor:pointer;display:grid;place-items:center;touch-action:manipulation}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 82 | `.fvai-send{background:var(--accent);color:var(--on-accent)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 83 | `.fvai-mic{background:var(--accent-soft);color:var(--accent)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 84 | `.fvai-mic[aria-pressed=true]{background:var(--bad);color:#fff}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 85 | `.fvai-send:disabled,.fvai-mic:disabled{opacity:.45;cursor:not-allowed}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 86 | `.fvai-send svg,.fvai-mic svg{width:20px;height:20px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 87 | `.fvai-hint{font-size:.72rem;color:var(--muted);padding:0 12px 6px;flex:none}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 88 | `` | Blank line used to separate related code sections and improve readability. |
| 89 | `/* ---- security view ---- */` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 90 | `.fvai-sec h3{margin:8px 0 2px;font-size:.95rem}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 91 | `.fvai-sec p{margin:0;font-size:.88rem}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 92 | `.fvai-issue{border:1px solid var(--line);border-left-width:5px;border-radius:10px;padding:8px 10px;font-size:.88rem;background:var(--card)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 93 | `.fvai-issue.critical,.fvai-issue.high{border-left-color:var(--bad)}.fvai-issue.medium{border-left-color:var(--warn-line)}.fvai-issue.low{border-left-color:var(--accent)}.fvai-is...` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 94 | `.fvai-issue .fvai-ih{display:flex;gap:6px;align-items:center;flex-wrap:wrap;font-weight:700}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 95 | `.fvai-issue .fix{display:block;margin-top:4px;color:var(--muted)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 96 | `.fvai-issue time{margin-left:auto;font-weight:400;font-size:.75rem;color:var(--muted)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 97 | `.fvai-audit{font-family:ui-monospace,Consolas,monospace;font-size:.76rem;border-bottom:1px solid var(--line);padding:3px 0;word-break:break-word}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 98 | `` | Blank line used to separate related code sections and improve readability. |
| 99 | `body.fvai-on footer{padding-bottom:calc(16px + 76px + env(safe-area-inset-bottom,0px))}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 100 | `@media print{.fvai{display:none!important}}` | Starts responsive styling that applies only when the stated screen condition is met. |
| 101 | `` | Blank line used to separate related code sections and improve readability. |
| 102 | `/* compact toolbar + more room for messages */` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 103 | `.fvai-tools{flex-wrap:nowrap;gap:4px;padding:5px 8px;overflow-x:auto}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 104 | `.fvai-tools .fvai-act{font-size:.78rem;padding:3px 9px;min-height:30px;white-space:nowrap;flex:none}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 105 | `.fvai-tools select{min-height:30px;padding:2px 4px;font-size:.8rem;flex:none}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 106 | `.fvai-talking .fvai-chips,.fvai-talking .fvai-hint{display:none}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 107 | `@media(max-height:700px){.fvai-hint{display:none}}` | Starts responsive styling that applies only when the stated screen condition is met. |

## `css/portal.css`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `.portal{max-width:460px;margin:8vh auto}.portal input{display:block;width:100%;padding:12px;margin:8px 0 16px;border:1px solid #aaa;border-radius:8px}.portal button,button{paddi...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 2 | `.sync-consent{display:block;margin:12px 0;line-height:1.5}.sync-consent input{width:auto;display:inline-block;margin:0 8px 0 0}.portal form label{display:block;margin:8px 0}.por...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 3 | `` | Blank line used to separate related code sections and improve readability. |
| 4 | `/* Refined staff portal and authentication layouts */` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 5 | `.portal-auth{width:min(100% - 32px,520px);max-width:520px;margin:clamp(28px,6vh,72px) auto 48px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 6 | `.portal-back{display:inline-flex;align-items:center;gap:8px;margin:0 0 18px;text-decoration:none;font-weight:600}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 7 | `.auth-panel{position:relative;padding:clamp(24px,5vw,42px);border:1px solid color-mix(in srgb,var(--line,#8b9a9d) 55%,transparent);border-radius:22px;background:var(--surface,rg...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 8 | `.auth-mark{display:grid;place-items:center;width:48px;height:48px;margin-bottom:18px;border-radius:15px;background:var(--accent,#247b64);color:white;font-weight:700;letter-spaci...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 9 | `.auth-eyebrow{margin:0 0 8px;font-size:.72rem;font-weight:700;letter-spacing:.14em;opacity:.65}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 10 | `.auth-panel h1{margin:0 0 8px;font-size:clamp(1.8rem,5vw,2.35rem);letter-spacing:-.045em}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 11 | `.auth-description{margin:0 0 26px;opacity:.76;line-height:1.55}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 12 | `.auth-panel form>label{display:block;margin:16px 0 7px;font-size:.9rem;font-weight:600}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 13 | `.auth-panel input{display:block;width:100%;min-height:48px;padding:12px 14px;border:1px solid var(--line,#aab7b9);border-radius:10px;background:var(--paper,#fff);color:inherit;f...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 14 | `.auth-panel input:focus{outline:3px solid color-mix(in srgb,var(--accent,#247b64) 25%,transparent);border-color:var(--accent,#247b64)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 15 | `.password-wrap{position:relative}.password-wrap input{padding-right:54px}.password-toggle{position:absolute;right:6px;top:50%;transform:translateY(-50%);display:grid;place-items...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 16 | `.auth-submit{width:100%;min-height:49px;margin-top:22px;border:0;border-radius:11px;background:var(--accent,#247b64);color:white;font:inherit;font-weight:700;transition:transfor...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 17 | `.auth-submit:hover{filter:brightness(1.07);transform:translateY(-1px)}.auth-submit:disabled{opacity:.65;cursor:wait;transform:none}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 18 | `.auth-notice{min-height:1.5em;margin:14px 0 0;font-size:.9rem;color:var(--danger,#b54747)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 19 | `.auth-footnote{margin:20px 0 0;padding-top:16px;border-top:1px solid color-mix(in srgb,var(--line,#8b9a9d) 45%,transparent);font-size:.8rem;line-height:1.55;opacity:.7}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 20 | `.auth-switch{display:flex;justify-content:center;flex-wrap:wrap;gap:14px;margin-top:20px;font-size:.88rem}.auth-switch span{opacity:.7}.auth-switch a{font-weight:600}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 21 | `.auth-panel select{display:block;width:100%;min-height:48px;padding:12px 14px;border:1px solid var(--line,#aab7b9);border-radius:10px;background:var(--paper,#fff);color:inherit;...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 22 | `@media(max-width:480px){.auth-panel{border-radius:16px}.auth-switch{gap:10px}}` | Starts responsive styling that applies only when the stated screen condition is met. |
| 23 | `.portal-actions{display:flex;gap:10px;flex-wrap:wrap;margin:18px 0 24px}.portal-actions .btn,.portal-actions button{display:inline-flex;align-items:center;justify-content:center...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 24 | `` | Blank line used to separate related code sections and improve readability. |
| 25 | `/* Admin dashboard: responsive working tab navigation */` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 26 | `.admin-tabs{display:flex;gap:8px;overflow-x:auto;padding:8px;margin:18px 0 22px;border:1px solid var(--line);border-radius:14px;background:var(--card);scrollbar-width:thin}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 27 | `.admin-tabs .admin-tab{flex:0 0 auto;border:1px solid transparent;border-radius:9px;background:transparent;color:var(--muted);padding:10px 15px;font:inherit;font-weight:600;curs...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 28 | `.admin-tabs .admin-tab:hover{background:var(--accent-soft);color:var(--accent)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 29 | `.admin-tabs .admin-tab.is-active{background:var(--accent);color:var(--on-accent)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 30 | `.admin-tabs .admin-tab:focus-visible{outline:3px solid var(--accent);outline-offset:2px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 31 | `.admin-tab-panel{animation:adminPanelIn .16s ease-out}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 32 | `@keyframes adminPanelIn{from{opacity:.65;transform:translateY(4px)}to{opacity:1;transform:translateY(0)}}` | Defines a CSS rule group such as a media query or keyframes animation. |
| 33 | `@media(max-width:600px){.admin-tabs{margin-inline:-4px}.admin-tabs .admin-tab{padding:9px 12px;font-size:.9rem}}` | Starts responsive styling that applies only when the stated screen condition is met. |
| 34 | `` | Blank line used to separate related code sections and improve readability. |
| 35 | `.auth-tabs{display:flex;gap:8px;margin:0 0 16px}.auth-tabs .btn{flex:1;min-height:44px;text-align:center}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 36 | `.auth-panel form[hidden]{display:none}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 37 | `.auth-alt{margin:14px 0 0;text-align:center;font-size:.9rem}.link-btn{background:none;border:0;padding:0;font:inherit;font-weight:700;color:var(--accent,#247b64);text-decoration...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |

## `css/professional.css`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `/* FaceVector Professional UI refresh — presentation layer only.` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 2 | `   Keeps existing page markup, IDs, camera handlers, API calls and feature logic intact. */` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 3 | `:root{` | Defines global CSS variables such as the original page, card, text, and accent colours. |
| 4 | `  --fv-radius:18px;` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 5 | `  --fv-shadow:0 14px 38px rgba(15,23,42,.075);` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 6 | `  --fv-shadow-hover:0 18px 44px rgba(15,23,42,.12);` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 7 | `  --fv-surface:color-mix(in srgb,var(--card) 96%,var(--accent) 4%);` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 8 | `  --fv-soft:color-mix(in srgb,var(--card) 88%,var(--accent) 12%);` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 9 | `}` | Ends the current CSS selector or at-rule block. |
| 10 | `html{scroll-padding-top:92px}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 11 | `body{font-family:Inter,ui-sans-serif,system-ui,-apple-system,"Segoe UI",sans-serif;letter-spacing:-.012em;background:linear-gradient(145deg,color-mix(in srgb,var(--paper) 38%,va...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 12 | `body:before{content:"";position:fixed;inset:0;pointer-events:none;z-index:-1;background:radial-gradient(ellipse at 12% 4%,color-mix(in srgb,var(--accent) 9%,transparent),transpa...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 13 | `header{background:color-mix(in srgb,var(--card) 88%,transparent);backdrop-filter:blur(18px);-webkit-backdrop-filter:blur(18px);border-bottom:1px solid color-mix(in srgb,var(--li...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 14 | `.bar{max-width:1280px;padding:13px clamp(14px,3vw,30px);gap:16px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 15 | `.brand{font-size:1.08rem;font-weight:800;letter-spacing:-.04em;gap:12px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 16 | `.brand i{width:30px;height:30px;border-radius:10px;background:linear-gradient(135deg,var(--accent),color-mix(in srgb,var(--accent) 48%,#22c5a5));box-shadow:0 5px 14px color-mix(...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 17 | `.brand i:after{content:"FV";position:absolute;inset:0;display:grid;place-items:center;color:#fff;font-size:10px;font-style:normal;font-weight:900;letter-spacing:-.04em}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 18 | `nav{gap:5px;scrollbar-width:none;padding:3px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 19 | `nav a{font-size:.9rem;font-weight:650;padding:8px 12px;border-radius:10px;transition:background .18s,color .18s,transform .18s}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 20 | `nav a:hover{transform:translateY(-1px)}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 21 | `main{max-width:1280px;padding:clamp(22px,4vw,48px) clamp(14px,3vw,30px) 64px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 22 | `footer{background:color-mix(in srgb,var(--card) 88%,transparent);backdrop-filter:blur(14px);border-top:1px solid var(--line)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 23 | `h1{font-size:clamp(2rem,4.6vw,3.35rem);letter-spacing:-.055em;font-weight:850;line-height:1.04;margin-bottom:14px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 24 | `h2{font-size:clamp(1.18rem,2vw,1.48rem);font-weight:800;letter-spacing:-.035em;margin:28px 0 14px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 25 | `h3{font-weight:750;letter-spacing:-.025em}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 26 | `.lead{font-size:clamp(1rem,1.5vw,1.15rem);line-height:1.75;max-width:65ch}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 27 | `.hero{gap:clamp(22px,5vw,64px);padding:clamp(22px,4vw,42px);margin:0 0 28px;border:1px solid color-mix(in srgb,var(--line) 70%,transparent);border-radius:26px;background:linear-...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 28 | `.hero>div:first-child{position:relative;z-index:1}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 29 | `.hero .illus{box-shadow:0 16px 40px rgba(15,23,42,.08);border-radius:20px;max-height:320px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 30 | `.grid{gap:18px}.grid.sm{gap:14px}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 31 | `.card{background:var(--fv-surface);border:1px solid color-mix(in srgb,var(--line) 82%,transparent);border-radius:var(--fv-radius);padding:clamp(17px,2vw,23px);box-shadow:0 5px 1...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 32 | `.card:hover{border-color:color-mix(in srgb,var(--accent) 45%,var(--line));box-shadow:var(--fv-shadow-hover)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 33 | `a.card:hover{transform:translateY(-3px);box-shadow:var(--fv-shadow-hover)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 34 | `.stats{gap:14px;margin:24px 0 32px;grid-template-columns:repeat(auto-fit,minmax(180px,1fr))}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 35 | `.stat{position:relative;overflow:hidden;min-height:112px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 36 | `.stat:after{content:"";position:absolute;width:90px;height:90px;border-radius:50%;right:-28px;top:-32px;background:color-mix(in srgb,var(--accent) 10%,transparent)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 37 | `.stat b{font-size:clamp(1.8rem,3vw,2.35rem);font-weight:850;letter-spacing:-.06em}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 38 | `.stat span{font-weight:600}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 39 | `.btn{border-radius:11px;padding:11px 18px;min-height:44px;font-weight:750;letter-spacing:-.01em;box-shadow:0 5px 12px color-mix(in srgb,var(--accent) 17%,transparent);transition...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 40 | `.btn:hover{transform:translateY(-1px);box-shadow:0 8px 18px color-mix(in srgb,var(--accent) 23%,transparent)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 41 | `.btn.alt{box-shadow:none;border:1px solid color-mix(in srgb,var(--accent) 20%,var(--line))}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 42 | `input,select,textarea{border-radius:11px;border-color:var(--line);min-height:44px;transition:border-color .16s,box-shadow .16s}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 43 | `input:focus,select:focus,textarea:focus{outline:0;border-color:var(--accent);box-shadow:0 0 0 4px color-mix(in srgb,var(--accent) 13%,transparent)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 44 | `label{font-size:.92rem;font-weight:750;margin-top:14px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 45 | `.cam{border-radius:18px;border:1px solid rgba(255,255,255,.12);box-shadow:0 14px 34px rgba(2,6,23,.18);background:linear-gradient(135deg,#0b1220,#18243a)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 46 | `.cam .live{font-weight:750;letter-spacing:.02em;padding:5px 11px;backdrop-filter:blur(8px)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 47 | `.status,.result{border-radius:13px;padding:13px 15px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 48 | `.badge{font-weight:750;padding:4px 11px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 49 | `.meter{height:9px;border-radius:99px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 50 | `table{border-collapse:separate;border-spacing:0;min-width:560px;background:var(--card);border-radius:14px;overflow:hidden}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 51 | `th,td{padding:12px 14px;border-bottom:1px solid var(--line)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 52 | `th{background:color-mix(in srgb,var(--accent-soft) 55%,var(--card));font-size:.76rem;font-weight:800;letter-spacing:.07em}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 53 | `tr:last-child td{border-bottom:0}.scroll{border:1px solid var(--line);border-radius:15px;background:var(--card)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 54 | `.themepanel{border-radius:16px;box-shadow:var(--fv-shadow-hover)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 55 | `#toast{border-radius:12px;box-shadow:var(--fv-shadow-hover)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 56 | `/* Portal pages */` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 57 | `.portal{max-width:560px;margin:clamp(28px,8vh,90px) auto;padding:clamp(20px,4vw,34px);border:1px solid var(--line);border-radius:22px;background:var(--card);box-shadow:var(--fv-...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 58 | `.portal-grid{gap:16px}.portal-grid .card{min-width:0}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 59 | `body>main>header,main>header{display:flex;align-items:center;gap:14px;justify-content:space-between;flex-wrap:wrap;margin:0 0 26px;padding:14px 18px;border:1px solid var(--line)...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 60 | `main>header>a{font-weight:850;font-size:1.05rem;text-decoration:none;color:var(--ink)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 61 | `#clock{font-variant-numeric:tabular-nums;font-weight:750;color:var(--muted)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 62 | `.portal button,button{font:inherit}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 63 | `/* Assistant surfaces inherit theme but gain a more polished finish */` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 64 | `.fvai{border:1px solid color-mix(in srgb,var(--line) 70%,transparent)!important;border-radius:22px!important;box-shadow:0 24px 70px rgba(2,6,23,.22)!important;overflow:hidden}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 65 | `.fvai-head{background:linear-gradient(115deg,var(--accent),color-mix(in srgb,var(--accent) 60%,#14b8a6))!important}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 66 | `.fvai-msg{border-radius:15px!important;padding:11px 14px!important}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 67 | `.fvai-foot textarea{border-radius:13px!important}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 68 | `.fvai-send,.fvai-mic{border-radius:13px!important}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 69 | `:focus-visible{outline:3px solid color-mix(in srgb,var(--accent) 70%,white);outline-offset:3px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 70 | `@media(max-width:780px){` | Starts responsive styling that applies only when the stated screen condition is met. |
| 71 | `  .bar{align-items:flex-start}.brand{margin-right:0}nav{width:100%;order:3;padding-bottom:2px}nav a{font-size:.84rem;padding:8px 10px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 72 | `  .hero{grid-template-columns:1fr;border-radius:20px}.hero .illus{max-height:240px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 73 | `  main{padding-top:22px}.stats{grid-template-columns:repeat(2,minmax(0,1fr))}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 74 | `  body>main>header,main>header{align-items:flex-start}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 75 | `}` | Ends the current CSS selector or at-rule block. |
| 76 | `@media(max-width:460px){` | Starts responsive styling that applies only when the stated screen condition is met. |
| 77 | `  .stats{grid-template-columns:1fr 1fr;gap:9px}.stat{padding:14px;min-height:94px}.stat b{font-size:1.65rem}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 78 | `  .row>.btn{flex:1 1 100%;text-align:center}.card{padding:16px}main{padding-left:12px;padding-right:12px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 79 | `  .fvai{width:calc(100vw - 20px)!important;right:10px!important;bottom:10px!important;max-height:calc(100dvh - 20px)!important}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 80 | `}` | Ends the current CSS selector or at-rule block. |
| 81 | `@media(prefers-reduced-motion:reduce){*,*:before,*:after{scroll-behavior:auto!important;transition:none!important;animation:none!important}}` | Starts responsive styling that applies only when the stated screen condition is met. |
| 82 | `` | Blank line used to separate related code sections and improve readability. |
| 83 | `/* Typography refresh — cleaner, more confident dashboard lettering */` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 84 | `:root{` | Defines global CSS variables such as the original page, card, text, and accent colours. |
| 85 | `  --fv-font: 'Space Grotesk', 'Segoe UI', system-ui, -apple-system, sans-serif;` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 86 | `  --fv-heading-weight: 700;` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 87 | `}` | Ends the current CSS selector or at-rule block. |
| 88 | `html,body,button,input,select,textarea{font-family:var(--fv-font)}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 89 | `body{font-size:15.5px;line-height:1.68;letter-spacing:-.008em;font-weight:400;font-feature-settings:"kern" 1,"liga" 1}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 90 | `h1,h2,h3,h4,h5,h6,.brand,.stat b,.btn,button{font-family:var(--fv-font);font-synthesis:none}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 91 | `h1{font-weight:700;letter-spacing:-.065em;line-height:1.02;text-wrap:balance}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 92 | `h2{font-weight:700;letter-spacing:-.045em;line-height:1.18;text-wrap:balance}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 93 | `h3{font-weight:700;letter-spacing:-.035em;line-height:1.25}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 94 | `p,.lead,.muted{letter-spacing:-.006em}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 95 | `.lead{font-weight:400;line-height:1.78}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 96 | `.brand{font-weight:700;letter-spacing:-.055em}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 97 | `nav a{font-weight:600;letter-spacing:-.018em}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 98 | `.btn,button{font-weight:700;letter-spacing:-.02em}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 99 | `label,th,.badge,.status,.result{font-weight:700;letter-spacing:.005em}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 100 | `label{font-size:.88rem}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 101 | `th{letter-spacing:.075em;text-transform:uppercase}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 102 | `input,select,textarea{font-size:.96rem;font-weight:500;letter-spacing:-.01em}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 103 | `input::placeholder,textarea::placeholder{font-weight:400;letter-spacing:0;opacity:.68}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 104 | `.stat b{font-weight:700;letter-spacing:-.07em;font-variant-numeric:tabular-nums}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 105 | `.stat span,.card small{font-weight:600;letter-spacing:-.005em}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 106 | `#clock,.big,.meter,.result{font-variant-numeric:tabular-nums}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 107 | `@media(max-width:600px){` | Starts responsive styling that applies only when the stated screen condition is met. |
| 108 | `  body{font-size:14.5px}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 109 | `  h1{letter-spacing:-.055em}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 110 | `  h2{letter-spacing:-.035em}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 111 | `  .lead{line-height:1.7}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 112 | `}` | Ends the current CSS selector or at-rule block. |
| 113 | `` | Blank line used to separate related code sections and improve readability. |
| 114 | `` | Blank line used to separate related code sections and improve readability. |
| 115 | `/* Main navigation as a compact dropdown list */` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 116 | `.page-nav{display:flex;align-items:center;gap:10px;min-width:190px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 117 | `.nav-label{margin:0;color:var(--muted);font-size:.82rem;font-weight:700;white-space:nowrap}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 118 | `.nav-select{width:min(240px,42vw);min-width:180px;min-height:44px;margin:0;padding:9px 38px 9px 13px;` | Starts a selector rule; the declarations inside it style the matching page elements. |
| 119 | `  color:var(--ink);background:var(--card);border:1px solid var(--line);border-radius:12px;` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 120 | `  font:600 .92rem var(--fv-font);cursor:pointer;box-shadow:0 3px 10px rgba(15,23,42,.045)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 121 | `.nav-select:hover{border-color:var(--accent)}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 122 | `.nav-select:focus-visible{outline:3px solid color-mix(in srgb,var(--accent) 35%,transparent);outline-offset:2px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 123 | `@media(max-width:780px){.bar{align-items:center;flex-wrap:wrap}.page-nav{order:3;width:auto;flex:1 1 220px}.nav-select{width:100%;max-width:320px}}` | Starts responsive styling that applies only when the stated screen condition is met. |
| 124 | `@media(max-width:460px){.page-nav{flex:1 1 100%;order:3}.nav-select{max-width:none;width:100%}}` | Starts responsive styling that applies only when the stated screen condition is met. |
| 125 | `` | Blank line used to separate related code sections and improve readability. |
| 126 | `/* Consistent typography and accessible dropdown options across all portals */` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 127 | `.nav-select,.nav-select option,.nav-select optgroup{font-family:var(--fv-font);color:var(--ink);background-color:var(--card)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 128 | `.nav-select{font-weight:600;letter-spacing:-.012em}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 129 | `.page-nav{flex-shrink:0}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 130 | `@media(max-width:780px){.page-nav{min-width:0;flex:1 1 220px}.nav-select{max-width:100%;min-width:0}}` | Starts responsive styling that applies only when the stated screen condition is met. |
| 131 | `` | Blank line used to separate related code sections and improve readability. |
| 132 | `/* Responsive teacher attendance workspace */` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 133 | `.teacher-attendance{max-width:1380px}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 134 | `.attendance-hero{display:flex;align-items:flex-end;justify-content:space-between;gap:18px;margin:4px 0 22px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 135 | `.att-kicker{display:block;color:var(--accent);font-size:.69rem;font-weight:800;letter-spacing:.15em}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 136 | `.attendance-hero h1{margin:7px 0 10px}.attendance-hero .lead{margin:0;max-width:68ch}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 137 | `.teacher-only,.att-live,.att-count{display:inline-flex;align-items:center;gap:8px;padding:8px 12px;border-radius:99px;background:var(--ok-soft);color:var(--ok);font-size:.75rem;...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 138 | `.teacher-only>span{width:8px;height:8px;border-radius:50%;background:currentColor}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 139 | `.att-steps{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:12px;margin:20px 0}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 140 | `.att-steps>div{display:flex;align-items:center;gap:12px;padding:13px 15px;border:1px solid var(--line);border-radius:15px;background:var(--card)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 141 | `.att-steps b{display:grid;place-items:center;flex:0 0 36px;height:36px;border-radius:11px;background:var(--accent-soft);color:var(--accent)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 142 | `.att-steps strong,.att-steps small{display:block}.att-steps strong{font-size:.88rem}.att-steps small{font-size:.73rem;color:var(--muted)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 143 | `.att-summary{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:12px;margin:18px 0 20px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 144 | `.att-summary article{padding:15px 17px;border:1px solid var(--line);border-radius:15px;background:var(--card);min-width:0}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 145 | `.att-summary article span,.att-summary article small{display:block;color:var(--muted);font-size:.76rem}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 146 | `.att-summary article strong{display:block;font-size:1.45rem;letter-spacing:-.045em;line-height:1.3;overflow-wrap:anywhere}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 147 | `.att-summary article small{font-size:.69rem}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 148 | `.att-columns{display:grid;grid-template-columns:minmax(0,1.2fr) minmax(300px,.8fr);gap:17px;align-items:start}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 149 | `.att-scanner,.att-records{min-width:0}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 150 | `.att-card-head{display:flex;justify-content:space-between;align-items:center;gap:10px;margin-bottom:14px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 151 | `.att-card-head h2{margin:4px 0 0}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 152 | `.att-live{background:var(--accent-soft);color:var(--muted);font-size:.66rem}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 153 | `.att-count{background:var(--accent-soft);color:var(--accent);font-size:.66rem}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 154 | `.att-fields{display:grid;grid-template-columns:1fr 1fr;gap:12px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 155 | `.att-fields label{display:block;margin:0 0 5px}.att-fields input,.att-fields select{width:100%;margin:0}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 156 | `.att-gps{display:flex;justify-content:space-between;align-items:center;gap:12px;padding:11px 13px;margin-top:12px;border:1px solid var(--line);border-radius:13px;background:var(...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 157 | `.att-gps>div{display:flex;align-items:center;gap:10px;min-width:0}.att-gps-icon{font-size:1.4rem;color:var(--accent)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 158 | `.att-gps strong,.att-gps small{display:block}.att-gps small{font-size:.73rem;color:var(--muted);overflow-wrap:anywhere}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 159 | `.att-gps .btn{flex:0 0 auto}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 160 | `.att-note,.att-record-intro{font-size:.76rem;color:var(--muted);line-height:1.55;margin:11px 0}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 161 | `.att-camera{margin-top:10px;aspect-ratio:16/10;max-height:440px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 162 | `.att-camera .ph{line-height:1.8}.att-camera .ph small{font-size:.8rem}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 163 | `.att-camera-label{position:absolute;top:11px;right:11px;padding:5px 9px;border-radius:7px;background:rgba(0,0,0,.48);color:white;font-size:.61rem;font-weight:800;letter-spacing:...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 164 | `.att-camera-actions{margin-top:12px}.att-camera-actions #start{flex:2 1 180px}.att-camera-actions #flip{flex:1 1 130px}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 165 | `.att-batch{font-size:.75rem;margin-top:10px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 166 | `.att-records .scroll{max-width:100%}.att-records table{min-width:520px}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 167 | `.att-links{display:flex;flex-wrap:wrap;gap:8px;margin-top:14px}.att-links .btn{flex:1 1 130px;text-align:center;font-size:.78rem;padding:9px 10px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 168 | `.att-guidance{margin-top:18px;padding:13px;border-radius:13px;background:var(--accent-soft);font-size:.78rem}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 169 | `.att-guidance strong{display:block;margin-bottom:4px}.att-guidance p{color:var(--muted);line-height:1.55}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 170 | `@media(max-width:900px){.att-columns{grid-template-columns:1fr}.att-records{order:2}}` | Starts responsive styling that applies only when the stated screen condition is met. |
| 171 | `@media(max-width:620px){.attendance-hero{align-items:flex-start;flex-direction:column}.att-steps{grid-template-columns:1fr;gap:8px}.att-steps>div{padding:10px 12px}.att-summary{...` | Starts responsive styling that applies only when the stated screen condition is met. |
| 172 | `@media(max-width:380px){.att-summary{grid-template-columns:1fr}.teacher-only{white-space:normal}}` | Starts responsive styling that applies only when the stated screen condition is met. |

## `css/style.css`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `/* ==========================================================================` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 2 | `   FaceVector Attendance - stylesheet` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 3 | `   Colours are CSS variables. js/theme.js recalculates ALL of them whenever the` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 4 | `   visitor changes mode (Auto / Light / Dark), preset or custom accent colour.` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 5 | `   The values below are only the fallback used before theme.js runs.` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 6 | `   ========================================================================== */` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 7 | `:root{` | Defines global CSS variables such as the original page, card, text, and accent colours. |
| 8 | `  --paper:#a8e0c9;        /* page background */` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 9 | `  --card:#ffffff;         /* panels */` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 10 | `  --ink:#16213e;          /* main text */` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 11 | `  --muted:#3b4660;        /* secondary text */` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 12 | `  --line:#d5dbe8;         /* borders */` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 13 | `  --accent:#2f54d6;       /* buttons, links */` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 14 | `  --on-accent:#ffffff;    /* text on accent buttons */` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 15 | `  --accent-soft:#e3e9ff;` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 16 | `  --field:#ffffff;        /* input background */` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 17 | `  --code-bg:#eef2f9;` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 18 | `  --hover:#f4f7fc;` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 19 | `  --ok:#14866d;   --ok-soft:#dcf3ec;` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 20 | `  --bad:#c8432b;  --bad-soft:#fbe5e0;` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 21 | `  --warn:#9a6a14; --warn-soft:#fdf0d5;` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 22 | `  --warn-line:#d99a2b;` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 23 | `  --shadow:0 6px 24px rgba(10,20,50,.12);` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 24 | `  color-scheme:light;` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 25 | `}` | Ends the current CSS selector or at-rule block. |
| 26 | `*{box-sizing:border-box;margin:0}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 27 | `[hidden]{display:none!important}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 28 | `html{scroll-behavior:smooth;-webkit-text-size-adjust:100%}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 29 | `body{font-family:'Space Grotesk',system-ui,-apple-system,'Segoe UI',sans-serif;color:var(--ink);line-height:1.55;background:var(--paper);min-height:100vh;min-height:100dvh;displ...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 30 | `a{color:var(--accent)}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 31 | `header{background:var(--card);border-bottom:1px solid var(--line);position:sticky;top:0;z-index:30;padding-top:env(safe-area-inset-top,0px)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 32 | `.bar{max-width:1120px;margin:auto;padding:10px 20px;display:flex;gap:14px;align-items:center;flex-wrap:wrap}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 33 | `.brand{font-weight:700;text-decoration:none;color:var(--ink);margin-right:auto;display:flex;align-items:center;gap:8px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 34 | `.brand i{width:14px;height:14px;border-radius:50%;background:var(--accent);box-shadow:8px 5px 0 -3px var(--ok)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 35 | `nav{display:flex;gap:2px;overflow-x:auto;max-width:100%;scrollbar-width:thin}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 36 | `nav a{text-decoration:none;color:var(--muted);padding:6px 10px;border-radius:6px;white-space:nowrap}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 37 | `nav a:hover,nav a.on{background:var(--accent-soft);color:var(--accent)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 38 | `main{max-width:1120px;width:100%;margin:auto;padding:28px 20px 50px;flex:1}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 39 | `footer{background:var(--card);border-top:1px solid var(--line);padding:16px 20px calc(16px + env(safe-area-inset-bottom,0px));text-align:center;color:var(--muted);font-size:.9rem}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 40 | `h1{font-size:clamp(1.9rem,5vw,3rem);line-height:1.1;margin-bottom:12px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 41 | `h2{font-size:1.25rem;margin-bottom:10px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 42 | `h3{font-size:1.05rem;margin:14px 0 6px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 43 | `p+p{margin-top:10px}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 44 | `.lead{color:var(--muted);max-width:62ch;margin-bottom:20px;font-size:1.05rem}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 45 | `.hero{display:grid;gap:28px;grid-template-columns:1.1fr .9fr;align-items:center;margin-bottom:10px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 46 | `@media(max-width:780px){.hero{grid-template-columns:1fr}}` | Starts responsive styling that applies only when the stated screen condition is met. |
| 47 | `.grid{display:grid;gap:18px;grid-template-columns:repeat(auto-fit,minmax(min(100%,290px),1fr))}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 48 | `.grid.sm{grid-template-columns:repeat(auto-fit,minmax(min(100%,210px),1fr))}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 49 | `.card{background:var(--card);border:1px solid var(--line);border-radius:12px;padding:20px;transition:background-color .25s,border-color .25s}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 50 | `a.card{text-decoration:none;color:var(--ink);display:block}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 51 | `a.card:hover{border-color:var(--accent);box-shadow:0 2px 0 var(--accent)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 52 | `.stats{display:grid;gap:14px;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));margin:20px 0}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 53 | `.stat b{display:block;font-size:2rem;line-height:1.2}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 54 | `.stat span{color:var(--muted);font-size:.9rem}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 55 | `` | Blank line used to separate related code sections and improve readability. |
| 56 | `/* ---- buttons and form fields ---- */` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 57 | `.btn{background:var(--accent);color:var(--on-accent);border:0;border-radius:8px;padding:10px 18px;font:inherit;cursor:pointer;text-decoration:none;display:inline-block;min-heigh...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 58 | `.btn:hover{filter:brightness(1.08)}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 59 | `.btn.alt{background:var(--accent-soft);color:var(--accent)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 60 | `.btn.danger{background:var(--bad-soft);color:var(--bad)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 61 | `.btn.small{padding:5px 12px;font-size:.88rem;min-height:34px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 62 | `.btn:disabled{opacity:.5;cursor:not-allowed}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 63 | `.btn:focus-visible,input:focus-visible,select:focus-visible,summary:focus-visible,.swatch:focus-visible,.seg button:focus-visible{outline:3px solid var(--accent);outline-offset:...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 64 | `.row{display:flex;gap:10px;flex-wrap:wrap;margin-top:14px;align-items:center}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 65 | `label{display:block;font-weight:600;margin:12px 0 4px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 66 | `input,select{width:100%;padding:10px;border:1px solid var(--line);border-radius:8px;font:inherit;font-size:max(16px,1rem);background:var(--field);color:var(--ink)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 67 | `input[type=range]{padding:0}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 68 | `input[type=color]{padding:2px;height:42px;cursor:pointer}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 69 | `.two{display:grid;gap:12px;grid-template-columns:1fr 1fr}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 70 | `@media(max-width:520px){.two{grid-template-columns:1fr}}` | Starts responsive styling that applies only when the stated screen condition is met. |
| 71 | `` | Blank line used to separate related code sections and improve readability. |
| 72 | `/* ---- camera box (works for laptop webcam, phone front and back camera) ---- */` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 73 | `.cam{position:relative;background:#0c1222;border-radius:10px;overflow:hidden;aspect-ratio:4/3}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 74 | `.cam video,.cam canvas{position:absolute;inset:0;width:100%;height:100%;object-fit:cover;transform:scaleX(-1)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 75 | `.cam.back video,.cam.back canvas{transform:none}   /* back camera is not mirrored */` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 76 | `.cam .ph{position:absolute;inset:0;display:grid;place-items:center;color:#9fb0d4;text-align:center;padding:20px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 77 | `.cam .live{position:absolute;top:10px;left:10px;background:rgba(0,0,0,.55);color:#fff;font-size:.78rem;padding:2px 10px;border-radius:99px;display:flex;gap:6px;align-items:center}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 78 | `.cam .live::before{content:"";width:8px;height:8px;border-radius:50%;background:#ff4d4d;animation:pulse 1.2s infinite}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 79 | `@keyframes pulse{50%{opacity:.25}}` | Defines a CSS rule group such as a media query or keyframes animation. |
| 80 | `.camsel{width:auto;max-width:100%;min-width:150px;flex:1 1 150px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 81 | `` | Blank line used to separate related code sections and improve readability. |
| 82 | `.status{margin-top:12px;padding:10px 12px;border-radius:8px;background:var(--accent-soft)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 83 | `.status.ok{background:var(--ok-soft);color:var(--ok)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 84 | `.status.bad{background:var(--bad-soft);color:var(--bad)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 85 | `.badge{display:inline-block;padding:2px 10px;border-radius:99px;font-size:.85rem;background:var(--accent-soft);color:var(--accent)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 86 | `.badge.ok{background:var(--ok-soft);color:var(--ok)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 87 | `.badge.warn{background:var(--warn-soft);color:var(--warn)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 88 | `.badge.bad{background:var(--bad-soft);color:var(--bad)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 89 | `.meter{height:8px;background:var(--line);border-radius:4px;overflow:hidden;min-width:70px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 90 | `.meter i{display:block;height:100%;background:var(--ok);width:0;transition:width .3s}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 91 | `.meter.low i{background:var(--bad)}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 92 | `.result{margin-top:12px;padding:14px;border-radius:10px;border:1px solid var(--line);background:var(--card)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 93 | `.result.ok{border-color:var(--ok)}.result.bad{border-color:var(--bad)}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 94 | `.big{font-size:1.5rem;font-weight:700;line-height:1.2}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 95 | `.muted{color:var(--muted)}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 96 | `table{width:100%;border-collapse:collapse}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 97 | `th,td{text-align:left;padding:9px 8px;border-bottom:1px solid var(--line);font-size:.95rem;vertical-align:middle}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 98 | `th{font-size:.82rem;text-transform:uppercase;letter-spacing:.04em;color:var(--muted)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 99 | `tr:hover td{background:var(--hover)}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 100 | `.scroll{overflow-x:auto}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 101 | `.filters{display:grid;gap:12px;grid-template-columns:repeat(auto-fit,minmax(170px,1fr));align-items:end}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 102 | `#map{width:100%;height:auto;background:var(--card);border:1px solid var(--line);border-radius:12px;touch-action:none}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 103 | `.chips{display:flex;gap:8px;flex-wrap:wrap;margin-top:10px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 104 | `.chip{display:inline-flex;align-items:center;gap:6px;background:var(--card);border:1px solid var(--line);border-radius:99px;padding:3px 12px;font-size:.9rem}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 105 | `.chip i{width:10px;height:10px;border-radius:50%;display:inline-block}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 106 | `code,.mono{font-family:ui-monospace,Consolas,monospace;font-size:.9em;background:var(--code-bg);padding:1px 6px;border-radius:5px;word-break:break-word}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 107 | `.formula{background:var(--code-bg);border-radius:8px;padding:12px 14px;font-family:ui-monospace,Consolas,monospace;margin:8px 0;overflow-x:auto}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 108 | `ul.clean{padding-left:20px}ul.clean li{margin:4px 0}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 109 | `details{border-bottom:1px solid var(--line);padding:10px 0}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 110 | `summary{cursor:pointer;font-weight:600}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 111 | `details p{margin-top:8px}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 112 | `.c1{fill:var(--accent)}.c2{fill:var(--ok)}.c3{fill:var(--bad)}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 113 | `` | Blank line used to separate related code sections and improve readability. |
| 114 | `/* ---- home page illustration (SVG follows the theme) ---- */` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 115 | `.illus{width:100%;background:var(--card);border:1px solid var(--line);border-radius:12px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 116 | `.illus .gl{stroke:var(--line)}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 117 | `.illus .tx{fill:var(--ink)}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 118 | `.illus .dash{stroke:var(--ink);stroke-dasharray:5 4}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 119 | `.illus .star{fill:#f2b632;stroke:var(--ink);stroke-width:1.5}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 120 | `` | Blank line used to separate related code sections and improve readability. |
| 121 | `/* ---- small helper classes (so no inline style attributes are needed: strict CSP) ---- */` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 122 | `.mt0{margin-top:0}.mt8{margin-top:8px}.mt12{margin-top:12px}.mt14{margin-top:14px}.mt22{margin-top:22px}.mt26{margin-top:26px}.mb26{margin-bottom:26px}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 123 | `.mw420{max-width:420px}.fs9{font-size:.9rem}.nomargin{margin:0}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 124 | `` | Blank line used to separate related code sections and improve readability. |
| 125 | `/* ---- toast ---- */` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 126 | `#toast{position:fixed;bottom:calc(20px + env(safe-area-inset-bottom,0px));left:50%;transform:translateX(-50%);background:var(--ink);color:var(--paper);padding:10px 18px;border-r...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 127 | `#toast.show{opacity:1}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 128 | `` | Blank line used to separate related code sections and improve readability. |
| 129 | `/* ---- theme (colour) panel ---- */` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 130 | `.themewrap{position:relative}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 131 | `.themebtn{display:inline-flex;align-items:center;gap:8px;background:var(--accent-soft);color:var(--accent);border:1px solid var(--line);border-radius:8px;padding:6px 12px;font:i...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 132 | `.themebtn i{width:14px;height:14px;border-radius:50%;background:var(--accent);border:2px solid var(--card);box-shadow:0 0 0 1px var(--line)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 133 | `.themepanel{position:absolute;right:0;top:calc(100% + 8px);width:min(320px,calc(100vw - 24px));background:var(--card);color:var(--ink);border:1px solid var(--line);border-radius...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 134 | `.themepanel h3{margin:0 0 6px;font-size:.8rem;text-transform:uppercase;letter-spacing:.05em;color:var(--muted)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 135 | `.themepanel section+section{margin-top:14px}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 136 | `.seg{display:grid;grid-template-columns:repeat(3,1fr);gap:4px;background:var(--code-bg);padding:4px;border-radius:10px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 137 | `.seg button{border:0;background:none;color:var(--ink);font:inherit;padding:7px 4px;border-radius:7px;cursor:pointer}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 138 | `.seg button[aria-pressed=true]{background:var(--accent);color:var(--on-accent)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 139 | `.swatches{display:flex;flex-wrap:wrap;gap:8px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 140 | `.swatch{width:34px;height:34px;border-radius:50%;border:3px solid var(--card);box-shadow:0 0 0 1px var(--line);cursor:pointer;padding:0;position:relative}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 141 | `.swatch[aria-pressed=true]{box-shadow:0 0 0 3px var(--ink)}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 142 | `.themepanel .row{margin-top:8px}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 143 | `.themepanel{max-height:min(80vh,560px);overflow:auto}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 144 | `.colpick{display:flex;flex-direction:column;gap:4px;font-size:.85rem;font-weight:600;margin:0;flex:1 1 120px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 145 | `.themepanel input[type=color]{width:100%;flex:none}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 146 | `.swatches{max-width:100%}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 147 | `` | Blank line used to separate related code sections and improve readability. |
| 148 | `/* phones and small tablets: brand + Colours on the first row, scrolling menu below, panel spans the screen */` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 149 | `@media(max-width:900px){` | Starts responsive styling that applies only when the stated screen condition is met. |
| 150 | `  .bar{position:relative;gap:8px 12px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 151 | `  .themewrap{position:static;order:2}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 152 | `  nav{order:3;width:100%}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 153 | `  .themepanel{left:12px;right:12px;width:auto;top:100%;margin-top:6px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 154 | `}` | Ends the current CSS selector or at-rule block. |
| 155 | `.dlg-back{position:fixed;inset:0;background:rgba(5,10,25,.6);display:grid;place-items:center;padding:16px;z-index:100;animation:fadein .2s}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 156 | `.dlg{background:var(--card);color:var(--ink);border:1px solid var(--line);border-radius:16px;box-shadow:var(--shadow);max-width:440px;width:100%;padding:24px;max-height:90vh;ove...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 157 | `.dlg-ico{font-size:2.4rem;line-height:1;margin-bottom:8px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 158 | `.dlg p{color:var(--muted);margin-bottom:10px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 159 | `.dlg .row .btn{flex:1 1 140px;text-align:center}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 160 | `@keyframes fadein{from{opacity:0}}` | Defines a CSS rule group such as a media query or keyframes animation. |
| 161 | `@media (prefers-reduced-motion:reduce){*{transition:none!important;scroll-behavior:auto!important;animation:none!important}}` | Starts responsive styling that applies only when the stated screen condition is met. |
| 162 | `@media print{header,footer,#toast{display:none}body{background:#fff;color:#000}}` | Starts responsive styling that applies only when the stated screen condition is met. |
| 163 | `` | Blank line used to separate related code sections and improve readability. |
| 164 | `` | Blank line used to separate related code sections and improve readability. |
| 165 | `/* Primary navigation: keep the key pages visible across the top like the reference design. */` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 166 | `.bar{max-width:100%;padding:10px clamp(14px,2vw,38px);gap:18px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 167 | `.brand{flex:0 0 auto;margin-right:0;gap:12px;white-space:nowrap}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 168 | `.brand i{width:42px;height:42px;border-radius:13px;box-shadow:none;position:relative}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 169 | `.brand i:after{content:'⌘';position:absolute;inset:0;display:grid;place-items:center;color:white;font-size:23px;font-style:normal}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 170 | `.brand span{display:flex;flex-direction:column;line-height:1.05;font-size:1.2rem}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 171 | `.brand small{font-size:.68rem;letter-spacing:.18em;font-weight:500;color:var(--muted);margin-top:4px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 172 | `.page-nav{display:flex;align-items:center;gap:4px;flex:1 1 auto;min-width:0;max-width:none;overflow-x:auto;white-space:nowrap;scrollbar-width:none}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 173 | `.page-nav::-webkit-scrollbar{display:none}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 174 | `.page-nav>a,.page-nav .nav-more>summary{display:inline-flex;align-items:center;justify-content:center;text-decoration:none;color:var(--muted);padding:11px 15px;border-radius:999...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 175 | `.page-nav>a:hover,.page-nav>a.on,.page-nav .nav-more[open]>summary{background:var(--accent);color:var(--on-accent)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 176 | `.page-nav .nav-more{position:relative;flex:0 0 auto}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 177 | `.page-nav .nav-more>summary::-webkit-details-marker{display:none}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 178 | `.nav-more-menu{position:absolute;right:0;top:calc(100% + 10px);z-index:60;min-width:220px;max-height:70vh;overflow:auto;padding:12px;background:var(--card);border:1px solid var(...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 179 | `.nav-more-menu section+section{border-top:1px solid var(--line);margin-top:8px;padding-top:8px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 180 | `.nav-more-menu strong{display:block;padding:5px 9px;color:var(--muted);font-size:.75rem;text-transform:uppercase;letter-spacing:.06em}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 181 | `.nav-more-menu a{display:block;padding:8px 10px;border-radius:8px;text-decoration:none;color:var(--ink);white-space:nowrap}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 182 | `.nav-more-menu a:hover,.nav-more-menu a.on{background:var(--accent-soft);color:var(--accent)}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 183 | `@media(max-width:900px){` | Starts responsive styling that applies only when the stated screen condition is met. |
| 184 | ` .bar{gap:8px 12px}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 185 | ` .brand{margin-right:auto}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 186 | ` .page-nav{order:3;flex-basis:100%;width:100%}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 187 | ` .themewrap{order:2}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 188 | ` .nav-more-menu{left:auto;right:0}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 189 | `}` | Ends the current CSS selector or at-rule block. |
| 190 | `@media(max-width:520px){` | Starts responsive styling that applies only when the stated screen condition is met. |
| 191 | ` .page-nav>a,.page-nav .nav-more>summary{padding:9px 12px;font-size:.92rem}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 192 | ` .brand i{width:36px;height:36px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 193 | ` .brand span{font-size:1.05rem}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 194 | `}` | Ends the current CSS selector or at-rule block. |
| 195 | `` | Blank line used to separate related code sections and improve readability. |
| 196 | `/* More menu: prevent the dropdown being clipped by the horizontally-scrollable nav. */` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 197 | `.page-nav{overflow:visible;flex-wrap:wrap}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 198 | `.nav-more{position:relative}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 199 | `.nav-more>summary{user-select:none}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 200 | `.nav-more>summary:focus-visible,.nav-more-menu a:focus-visible{outline:3px solid var(--accent);outline-offset:2px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 201 | `.nav-more-menu{width:min(310px,calc(100vw - 24px));max-height:min(72vh,560px);overflow-y:auto;overscroll-behavior:contain}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 202 | `.nav-more-menu section{padding:3px 0}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 203 | `.nav-more-menu a{white-space:normal;line-height:1.35;padding:10px 12px;min-height:40px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 204 | `.nav-more-menu a:active{background:var(--accent-soft)}` | Continues a CSS selector or declaration; it contributes to the visual design. |
| 205 | `@media(max-width:900px){` | Starts responsive styling that applies only when the stated screen condition is met. |
| 206 | `  .page-nav{overflow:visible;flex-wrap:wrap;white-space:normal;row-gap:5px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 207 | `  .nav-more-menu{position:absolute;left:0;right:auto;top:calc(100% + 6px);width:min(320px,calc(100vw - 28px));z-index:1001}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 208 | `}` | Ends the current CSS selector or at-rule block. |
| 209 | `@media(max-width:520px){` | Starts responsive styling that applies only when the stated screen condition is met. |
| 210 | `  .nav-more-menu{position:fixed;left:12px;right:12px;top:auto;bottom:12px;width:auto;max-height:70vh;border-radius:16px;padding:14px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 211 | `  .nav-more-menu a{padding:12px;min-height:44px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 212 | `}` | Ends the current CSS selector or at-rule block. |
| 213 | `` | Blank line used to separate related code sections and improve readability. |
| 214 | `/* More menu category links are functional navigation links, not decorative headings. */` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 215 | `.nav-more-menu .nav-more-group{display:flex;align-items:center;justify-content:space-between;padding:8px 9px;margin:2px 0 5px;border-radius:8px;color:var(--accent);font-weight:8...` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 216 | `.nav-more-menu .nav-more-group:hover,.nav-more-menu .nav-more-group:focus-visible{background:var(--accent-soft);outline-offset:2px}` | Sets a CSS property that controls appearance, layout, spacing, colour, typography, or interaction feedback. |
| 217 | `.nav-more-menu .nav-more-group span{font-size:1.25em}` | Continues a CSS selector or declaration; it contributes to the visual design. |

## `gps-monitoring.html`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `<!doctype html>` | Declares document information for the browser. |
| 2 | `<html lang="en"><head><meta charset="utf-8"><meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'self' https://cdn.socket.io https://unpkg.com; st...` | Starts the HTML document and identifies its language. |
| 3 | `<script src="js/theme.js"></script></head>` | Loads or starts JavaScript that powers page behaviour. |
| 4 | `<body><div id="nav"></div><main><header><a href="index.html">FaceVector</a><span id="clock"></span><button data-logout>Logout</button></header><h1>Live GPS Campus Monitoring</h1...` | Starts the visible page content. |

## `guard-dashboard.html`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `<!doctype html><html lang="en"><head><meta charset="utf-8"><meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'self' https://cdn.socket.io https:...` | Declares document information for the browser. |
| 2 | `<script src="js/theme.js"></script></head><body><div id="nav"></div><main><header><a href="index.html">GUARDGEN</a><span id="clock"></span><button data-logout>Logout</button></h...` | Loads or starts JavaScript that powers page behaviour. |

## `guard-login.html`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `<!doctype html>` | Declares document information for the browser. |
| 2 | `<html lang="en">` | Starts the HTML document and identifies its language. |
| 3 | `<head>` | Starts document metadata, page title, and linked resources. |
| 4 | `  <meta charset="utf-8">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 5 | `  <meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'self' https://cdn.jsdelivr.net https://unpkg.com; style-src 'self' https://fonts.googleapis...` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 6 | `  <meta name="viewport" content="width=device-width,initial-scale=1">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 7 | `  <meta name="theme-color" content="#102b35">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 8 | `  <link rel="preconnect" href="https://fonts.googleapis.com">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 9 | `  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>` | Loads an external font, stylesheet, icon, or related browser resource. |
| 10 | `  <link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&display=swap" rel="stylesheet">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 11 | `  <title>Security Guard Login \| FaceVector</title>` | Sets the page title shown in the browser tab. |
| 12 | `  <link rel="stylesheet" href="css/style.css">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 13 | `  <link rel="stylesheet" href="css/portal.css">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 14 | `  <link rel="stylesheet" href="css/professional.css">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 15 | `  <script src="js/theme.js"></script>` | Loads or starts JavaScript that powers page behaviour. |
| 16 | `</head>` | Ends the metadata/resource section. |
| 17 | `<body>` | Starts the visible page content. |
| 18 | `  <div id="nav"></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 19 | `  <main class="portal portal-auth">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 20 | `    <a class="portal-back" href="index.html">← Back to FaceVector</a>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 21 | `    <section class="auth-panel">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 22 | `      <div class="auth-mark" aria-hidden="true">FV</div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 23 | `      <p class="auth-eyebrow">FACEVECTOR · SECURE PORTAL</p>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 24 | `      <h1>Security Guard sign in</h1>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 25 | `      <p class="auth-description">Review campus alerts and monitor safety events.</p>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 26 | `      <form id="loginForm">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 27 | `        <label for="email">Institutional email</label>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 28 | `        <input id="email" name="email" type="email" autocomplete="username" maxlength="254" placeholder="you@institution.edu" required>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 29 | `        <label for="password">Password</label>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 30 | `        <div class="password-wrap">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 31 | `          <input id="password" name="password" type="password" autocomplete="current-password" maxlength="200" placeholder="Enter your password" required>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 32 | `          <button class="password-toggle" type="button" id="togglePassword" aria-label="Show password" aria-pressed="false">Show</button>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 33 | `        </div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 34 | `        <button class="auth-submit" type="submit" data-login="guard">Sign in as Security Guard</button>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 35 | `      </form>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 36 | `      <p id="notice" class="auth-notice" role="status" aria-live="polite"></p>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 37 | `      <p class="auth-footnote">Accounts are issued by your institution's administrator. If you cannot sign in, contact your administrator.</p>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 38 | `    </section>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 39 | `    <nav class="auth-switch" aria-label="Other portals">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 40 | `      <span>Other portals:</span>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 41 | `      <a href="teacher-login.html">Teacher</a>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 42 | `      <a href="admin-login.html">Admin</a>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 43 | `      <a href="guard-login.html">Guard</a>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 44 | `    </nav>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 45 | `  </main>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 46 | `  <script src="js/main.js"></script>` | Loads or starts JavaScript that powers page behaviour. |
| 47 | `  <script src="js/config.js"></script><script src="public/app.js"></script>` | Loads or starts JavaScript that powers page behaviour. |
| 48 | `</body>` | Ends the visible page content. |
| 49 | `</html>` | Closes the root HTML document. |

## `index.html`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `<!DOCTYPE html>` | Declares the document as modern HTML5 so the browser uses standards mode. |
| 2 | `<html lang="en">` | Starts the HTML document and identifies its language. |
| 3 | `<head>` | Starts document metadata, page title, and linked resources. |
| 4 | `<meta charset="utf-8">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 5 | `<meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'self' https://cdn.jsdelivr.net; style-src 'self' https://fonts.googleapis.com; font-src https...` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 6 | `<meta name="referrer" content="no-referrer">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 7 | `<meta name="color-scheme" content="light dark">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 8 | `<meta name="theme-color" content="#ffffff">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 9 | `<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 10 | `<title>Home \| FaceVector Attendance</title>` | Sets the page title shown in the browser tab. |
| 11 | `<link rel="preconnect" href="https://fonts.googleapis.com"><link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>` | Loads an external font, stylesheet, icon, or related browser resource. |
| 12 | `<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&display=swap" rel="stylesheet">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 13 | `<link rel="stylesheet" href="css/style.css">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 14 | `<link rel="stylesheet" href="css/assistant.css">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 15 | `<script src="js/theme.js"></script>` | Loads or starts JavaScript that powers page behaviour. |
| 16 | `<link rel="stylesheet" href="css/professional.css">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 17 | `</head>` | Ends the metadata/resource section. |
| 18 | `<body>` | Starts the visible page content. |
| 19 | `<div id="nav"></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 20 | `<main>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 21 | `<section class="hero">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 22 | `  <div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 23 | `    <h1>Attendance by face, stored as numbers</h1>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 24 | `    <p class="lead">Each face becomes a 128-number vector (an embedding). A new face is compared with the saved vectors by distance. If it is close enough, the person is marked ...` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 25 | `    <div class="row">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 26 | `      <a class="btn" href="register.html">Register a face</a>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 27 | `      <a class="btn alt" href="attendance.html">Take attendance</a>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 28 | `      <a class="btn alt" href="teacher-login.html">Teacher login</a>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 29 | `      <a class="btn alt" href="lab.html">See the 2D map</a>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 30 | `    </div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 31 | `  </div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 32 | `  <svg viewBox="0 0 360 260" role="img" aria-label="Face vectors drawn as clusters of dots on a 2D map" class="illus">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 33 | `    <g class="gl"><path d="M40 20V230M100 20V230M160 20V230M220 20V230M280 20V230M340 20V230M20 50H350M20 110H350M20 170H350M20 220H350"/></g>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 34 | `    <g class="c1"><circle cx="85" cy="80" r="8"/><circle cx="105" cy="95" r="8"/><circle cx="92" cy="105" r="8"/></g>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 35 | `    <g class="c2"><circle cx="230" cy="70" r="8"/><circle cx="248" cy="88" r="8"/><circle cx="222" cy="92" r="8"/></g>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 36 | `    <g class="c3"><circle cx="150" cy="190" r="8"/><circle cx="170" cy="200" r="8"/><circle cx="160" cy="176" r="8"/></g>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 37 | `    <g font-size="13" font-weight="700" class="tx"><text x="60" y="66">Person A</text><text x="212" y="56">Person B</text><text x="130" y="228">Person C</text></g>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 38 | `    <path d="M280 150L240 100" class="dash" fill="none"/>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 39 | `    <path d="M280 134l4 9 10 1-8 6 3 10-9-6-9 6 3-10-8-6 10-1z" class="star"/>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 40 | `    <text x="300" y="150" font-size="13" font-weight="700" class="tx">new face</text>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 41 | `  </svg>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 42 | `</section>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 43 | `` | Blank line used to separate related code sections and improve readability. |
| 44 | `<div class="stats">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 45 | `  <div class="card stat"><b id="s1">0</b><span>Registered people</span></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 46 | `  <div class="card stat"><b id="s2">0</b><span>Present today</span></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 47 | `  <div class="card stat"><b id="s3">0</b><span>Total records</span></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 48 | `</div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 49 | `` | Blank line used to separate related code sections and improve readability. |
| 50 | `<h2>How it works</h2>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 51 | `<div class="grid sm mb26">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 52 | `  <div class="card"><h3>1. Capture</h3><p>The laptop webcam or the phone front or back camera sees the face live in the browser.</p></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 53 | `  <div class="card"><h3>2. Embed</h3><p>A model turns the face into a 128-D vector. The background is ignored.</p></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 54 | `  <div class="card"><h3>3. Match</h3><p>The closest saved vector wins if its distance is below the threshold.</p></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 55 | `  <div class="card"><h3>4. Record</h3><p>Name, roll number, session, date and time are saved once per day.</p></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 56 | `</div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 57 | `` | Blank line used to separate related code sections and improve readability. |
| 58 | `<h2>Explore the project</h2>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 59 | `<div class="grid sm">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 60 | `  <a class="card" href="register.html"><h3>Register face</h3><p class="muted">Add a student with 5 face samples.</p></a>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 61 | `  <a class="card" href="attendance.html"><h3>Take attendance</h3><p class="muted">Live camera scan that marks people present.</p></a>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 62 | `  <a class="card" href="records.html"><h3>Records</h3><p class="muted">Filter, percentages, CSV download.</p></a>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 63 | `  <a class="card" href="teacher-login.html"><h3>Teacher portal</h3><p class="muted">Sign in to manage class sessions, attendance and assigned students.</p></a>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 64 | `  <a class="card" href="lab.html"><h3>2D Lab</h3><p class="muted">See face vectors on a 2D map.</p></a>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 65 | `  <a class="card" href="admin.html"><h3>Admin</h3><p class="muted">Manage students, threshold, backup.</p></a>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 66 | `  <a class="card" href="about.html"><h3>About</h3><p class="muted">Vector embedding, distance and the workflow.</p></a>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 67 | `</div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 68 | `</main>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 69 | `<div id="foot"></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 70 | `<script src="js/main.js"></script>` | Loads or starts JavaScript that powers page behaviour. |
| 71 | `<script src="js/assistant-core.js"></script><script src="js/assistant.js"></script>` | Loads or starts JavaScript that powers page behaviour. |
| 72 | `</body></html>` | Ends the visible page content. |

## `js/admin.js`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `/* Admin page: password login (salted PBKDF2 hash, lock-out, auto log-out),` | Comment/documentation for developers; it does not run as application code. |
| 2 | `   manage students, recognition settings, validated backup / restore.` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 3 | `   NOTE: everything runs in the browser, so this protects against casual access on a` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 4 | `   shared device. Real multi-user security needs a server (see README). */` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 5 | `(function () {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 6 | `  'use strict';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 7 | `  const say = (id, m, t) => setStatus($(id), m, t);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 8 | `  const AUTH = 'auth', LOCK = 'authlock', SESSION_MS = 15 * 60 * 1000, MAX_FAILS = 5, LOCK_MS = 5 * 60 * 1000, ITER = 150000;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 9 | `  let idleTimer = null;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 10 | `` | Blank line used to separate related code sections and improve readability. |
| 11 | `  /* ---------- password hashing (Web Crypto) ---------- */` | Comment/documentation for developers; it does not run as application code. |
| 12 | `  const b64 = buf => btoa(String.fromCharCode(...new Uint8Array(buf)));` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 13 | `  const unb64 = s => Uint8Array.from(atob(s), c => c.charCodeAt(0));` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 14 | `  async function hash(pw, saltBytes, iter) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 15 | `    if (!(window.crypto && crypto.subtle)) throw new Error('Secure crypto is not available. Open the site with https:// or localhost.');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 16 | `    const key = await crypto.subtle.importKey('raw', new TextEncoder().encode(pw), 'PBKDF2', false, ['deriveBits']);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 17 | `    return b64(await crypto.subtle.deriveBits({ name: 'PBKDF2', hash: 'SHA-256', salt: saltBytes, iterations: iter }, key, 256));` | Returns a result or changes the current program flow. |
| 18 | `  }` | Closes the current function, object, array, callback, or expression. |
| 19 | `  const same = (a, b) => { if (a.length !== b.length) return false; let d = 0; for (let i = 0; i < a.length; i++) d \|= a.charCodeAt(i) ^ b.charCodeAt(i); return d === 0; };` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 20 | `  async function makeAuth(pw) { const salt = crypto.getRandomValues(new Uint8Array(16)); return { salt: b64(salt), iter: ITER, hash: await hash(pw, salt, ITER) }; }` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 21 | `  async function verify(pw) { const a = store.get(AUTH, null); return !!a && same(await hash(pw, unb64(a.salt), a.iter), a.hash); }` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 22 | `  const strong = pw => pw.length >= 8 && /[A-Za-z]/.test(pw) && /\d/.test(pw);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 23 | `` | Blank line used to separate related code sections and improve readability. |
| 24 | `  /* ---------- session + lock-out ---------- */` | Comment/documentation for developers; it does not run as application code. |
| 25 | `  const isAdmin = () => Number(sessionStorage.getItem('adminUntil') \|\| 0) > Date.now();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 26 | `  function touch() { sessionStorage.setItem('adminUntil', String(Date.now() + SESSION_MS)); clearTimeout(idleTimer); idleTimer = setTimeout(() => { logout('Logged out after 15 m...` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 27 | `  function logout(msg) { sessionStorage.removeItem('adminUntil'); clearTimeout(idleTimer); show(); if (msg) say('loginMsg', msg); }` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 28 | `  const lock = () => store.get(LOCK, { fails: 0, until: 0 });` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 29 | `  const audit = (t, d, o) => { try { window.FVAudit && window.FVAudit.log(t, d, o); } catch (e) { /* auditing is best effort */ } }; // no passwords or personal data are ever pa...` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 30 | `  const need = () => { if (!isAdmin()) { audit('admin_action_denied', 'no_valid_session', 'blocked'); logout('Please log in again.'); return false; } touch(); return true; }; //...` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 31 | `` | Blank line used to separate related code sections and improve readability. |
| 32 | `  function show() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 33 | `    const has = !!store.get(AUTH, null), ok = isAdmin();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 34 | `    $('gate').hidden = ok \|\| !has; $('setup').hidden = ok \|\| has; $('panel').hidden = !ok;` | Reads or updates the browser page, its elements, or browser-provided information. |
| 35 | `    if (ok) render();` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 36 | `  }` | Closes the current function, object, array, callback, or expression. |
| 37 | `` | Blank line used to separate related code sections and improve readability. |
| 38 | `  $('setupForm').addEventListener('submit', async e => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 39 | `    e.preventDefault();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 40 | `    const p1 = $('sp1').value, p2 = $('sp2').value;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 41 | `    if (!strong(p1)) return say('setupMsg', 'Use at least 8 characters with letters and numbers.', 'bad');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 42 | `    if (p1 !== p2) return say('setupMsg', 'The two passwords do not match.', 'bad');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 43 | `    try { store.set(AUTH, await makeAuth(p1)); } catch (err) { return say('setupMsg', err.message, 'bad'); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 44 | `    $('sp1').value = $('sp2').value = ''; touch(); show(); toast('Admin password created');` | Reads or updates the browser page, its elements, or browser-provided information. |
| 45 | `  });` | Closes the current function, object, array, callback, or expression. |
| 46 | `` | Blank line used to separate related code sections and improve readability. |
| 47 | `  $('loginForm').addEventListener('submit', async e => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 48 | `    e.preventDefault();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 49 | `    const l = lock();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 50 | `    if (l.until > Date.now()) { audit('login_blocked', 'locked_out', 'blocked'); } if (l.until > Date.now()) return say('loginMsg', 'Too many wrong attempts. Try again in ' + Ma...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 51 | `    let ok = false;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 52 | `    try { ok = await verify($('pw').value); } catch (err) { return say('loginMsg', err.message, 'bad'); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 53 | `    $('pw').value = '';` | Reads or updates the browser page, its elements, or browser-provided information. |
| 54 | `    if (ok) { audit('login_ok', 'admin', 'ok'); store.set(LOCK, { fails: 0, until: 0 }); $('loginMsg').className = ''; $('loginMsg').textContent = ''; touch(); show(); return; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 55 | `    const fails = (l.until && l.until <= Date.now() ? 0 : l.fails) + 1;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 56 | `    audit(fails >= MAX_FAILS ? 'login_lockout' : 'login_failed', 'admin', 'failed');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 57 | `    store.set(LOCK, fails >= MAX_FAILS ? { fails: 0, until: Date.now() + LOCK_MS } : { fails, until: 0 });` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 58 | `    say('loginMsg', fails >= MAX_FAILS ? 'Too many wrong attempts. Locked for 5 minutes.' : 'Wrong password. ' + (MAX_FAILS - fails) + ' attempt(s) left.', 'bad');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 59 | `  });` | Closes the current function, object, array, callback, or expression. |
| 60 | `` | Blank line used to separate related code sections and improve readability. |
| 61 | `  $('forgot').onclick = () => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 62 | `    if (!confirm('Resetting the password DELETES all students, face data and records on this device. Continue?')) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 63 | `    if ((prompt('Type RESET to confirm') \|\| '').trim() !== 'RESET') return toast('Reset cancelled');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 64 | `    ['people', 'logs', 'settings', AUTH, LOCK].forEach(k => localStorage.removeItem(k));` | Reads or writes browser storage so local interface data can persist on this device. |
| 65 | `    audit('data_reset', 'forgot_password', 'ok');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 66 | `    toast('Everything cleared. Create a new password.'); show();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 67 | `  };` | Closes the current function, object, array, callback, or expression. |
| 68 | `  $('logout').onclick = () => logout();` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 69 | `  ['click', 'keydown'].forEach(ev => document.addEventListener(ev, () => { if (isAdmin()) touch(); }, { passive: true }));` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 70 | `` | Blank line used to separate related code sections and improve readability. |
| 71 | `  /* ---------- panel ---------- */` | Comment/documentation for developers; it does not run as application code. |
| 72 | `  function render() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 73 | `    const people = DB.people(), logs = DB.logs(), s = DB.settings();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 74 | `    $('a1').textContent = people.length; $('a2').textContent = logs.length;` | Reads or updates the browser page, its elements, or browser-provided information. |
| 75 | `    $('a3').textContent = new Set(logs.map(l => l.date)).size;` | Reads or updates the browser page, its elements, or browser-provided information. |
| 76 | `    $('plist').innerHTML = people.length ? people.map(p => \`<tr><td>${esc(p.name)}</td><td>${esc(p.roll)}</td><td>${esc(p.cls \|\| '-')}</td><td>${p.embeddings.length}</td>` | Reads or updates the browser page, its elements, or browser-provided information. |
| 77 | `      <td><button class="btn alt small" data-act="edit" data-id="${p.id}">Edit</button> <button class="btn danger small" data-act="del" data-id="${p.id}">Remove</button></td></t...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 78 | `      : '<tr><td colspan="5">No students yet.</td></tr>';` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 79 | `    $('thr').value = s.threshold; $('mar').value = s.margin;` | Reads or updates the browser page, its elements, or browser-provided information. |
| 80 | `    $('thrv').textContent = (+s.threshold).toFixed(2); $('marv').textContent = (+s.margin).toFixed(2);` | Reads or updates the browser page, its elements, or browser-provided information. |
| 81 | `  }` | Closes the current function, object, array, callback, or expression. |
| 82 | `` | Blank line used to separate related code sections and improve readability. |
| 83 | `  $('plist').addEventListener('click', e => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 84 | `    if (!need()) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 85 | `    const b = e.target.closest('button'); if (!b) return;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 86 | `    const id = +b.dataset.id, people = DB.people(), p = people.find(q => q.id === id); if (!p) return;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 87 | `    if (b.dataset.act === 'del') {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 88 | `      if (!confirm('Remove ' + p.name + '? Their past attendance records are kept.')) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 89 | `      DB.save('people', people.filter(q => q.id !== id)); toast('Student removed'); render(); return;` | Defines an arrow function, often used as a short callback or reusable operation. |
| 90 | `    }` | Closes the current function, object, array, callback, or expression. |
| 91 | `    const n = prompt('Name', p.name); if (n === null) return;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 92 | `    const rl = prompt('Roll / ID', p.roll); if (rl === null) return;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 93 | `    const cl = prompt('Class', p.cls \|\| ''); if (cl === null) return;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 94 | `    const nn = Check.name(n), rr = Check.roll(rl);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 95 | `    if (!nn \|\| !rr) return toast('Enter a valid name and roll number');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 96 | `    if (people.some(q => q.id !== id && String(q.roll).toLowerCase() === rr.toLowerCase())) return toast('Roll number already used');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 97 | `    Object.assign(p, { name: nn, roll: rr, cls: Check.cls(cl) });` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 98 | `    DB.save('people', people);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 99 | `    const logs = DB.logs(); logs.forEach(l => { if (l.id === id) { l.name = p.name; l.roll = p.roll; l.cls = p.cls; } }); DB.save('logs', logs);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 100 | `    toast('Student updated'); render();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 101 | `  });` | Closes the current function, object, array, callback, or expression. |
| 102 | `` | Blank line used to separate related code sections and improve readability. |
| 103 | `  $('thr').oninput = () => $('thrv').textContent = (+$('thr').value).toFixed(2);` | Reads or updates the browser page, its elements, or browser-provided information. |
| 104 | `  $('mar').oninput = () => $('marv').textContent = (+$('mar').value).toFixed(2);` | Reads or updates the browser page, its elements, or browser-provided information. |
| 105 | `  $('saveSet').onclick = () => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 106 | `    if (!need()) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 107 | `    const s = DB.settings(); s.threshold = Check.num($('thr').value, 0.3, 0.8, 0.5); s.margin = Check.num($('mar').value, 0, 0.2, 0.06);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 108 | `    if (DB.save('settings', s)) toast('Settings saved');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 109 | `  };` | Closes the current function, object, array, callback, or expression. |
| 110 | `` | Blank line used to separate related code sections and improve readability. |
| 111 | `  $('passForm').addEventListener('submit', async e => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 112 | `    e.preventDefault();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 113 | `    if (!need()) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 114 | `    const cur = $('cp').value, np = $('np').value;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 115 | `    try {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 116 | `      if (!(await verify(cur))) return say('passMsg', 'Current password is wrong.', 'bad');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 117 | `      if (!strong(np)) return say('passMsg', 'Use at least 8 characters with letters and numbers.', 'bad');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 118 | `      store.set(AUTH, await makeAuth(np));` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 119 | `    } catch (err) { return say('passMsg', err.message, 'bad'); }` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 120 | `    $('cp').value = $('np').value = ''; say('passMsg', 'Password changed.', 'ok');` | Reads or updates the browser page, its elements, or browser-provided information. |
| 121 | `  });` | Closes the current function, object, array, callback, or expression. |
| 122 | `` | Blank line used to separate related code sections and improve readability. |
| 123 | `  $('export').onclick = () => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 124 | `    if (!need()) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 125 | `    download('attendance-backup.json', JSON.stringify({ app: 'FaceVector', version: 2, people: DB.people(), logs: DB.logs(), settings: DB.settings() }), 'application/json');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 126 | `  };` | Closes the current function, object, array, callback, or expression. |
| 127 | `  $('import').onchange = e => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 128 | `    const f = e.target.files[0]; e.target.value = ''; if (!f \|\| !need()) return;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 129 | `    if (f.size > 20 * 1024 * 1024) return toast('File is too large (max 20 MB)');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 130 | `    const r = new FileReader();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 131 | `    r.onload = () => {` | Defines an arrow function, often used as a short callback or reusable operation. |
| 132 | `      try {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 133 | `        const d = JSON.parse(r.result);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 134 | `        if (!d \|\| !Array.isArray(d.people) \|\| !Array.isArray(d.logs)) throw new Error('bad file');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 135 | `        const people = d.people.map(Check.person).filter(Boolean), logs = d.logs.map(Check.log).filter(Boolean); // every record is re-validated` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 136 | `        if (!confirm(\`Replace all current data with ${people.length} students and ${logs.length} records from this backup?\`)) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 137 | `        DB.save('people', people); DB.save('logs', logs);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 138 | `        if (d.settings) { const s = d.settings; DB.save('settings', { threshold: Check.num(s.threshold, 0.3, 0.8, 0.5), margin: Check.num(s.margin, 0, 0.2, 0.06), session: Check...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 139 | `        toast('Backup imported'); render();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 140 | `      } catch (err) { toast('That file is not a valid backup'); }` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 141 | `    };` | Closes the current function, object, array, callback, or expression. |
| 142 | `    r.readAsText(f);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 143 | `  };` | Closes the current function, object, array, callback, or expression. |
| 144 | `` | Blank line used to separate related code sections and improve readability. |
| 145 | `  $('clearLogs').onclick = () => { if (need() && confirm('Delete ALL attendance records?')) { DB.save('logs', []); toast('Records deleted'); render(); } };` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 146 | `  $('clearAll').onclick = () => { if (need() && confirm('Delete ALL students, face data and records?')) { DB.save('people', []); DB.save('logs', []); toast('Everything deleted')...` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 147 | `` | Blank line used to separate related code sections and improve readability. |
| 148 | `  if (isAdmin()) touch();` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 149 | `  show();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 150 | `})();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |

## `js/assistant-core.js`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `/* FaceVector AI - core logic (no DOM access, no network, no eval).` | Comment/documentation for developers; it does not run as application code. |
| 2 | `   Contains: the website knowledge base (written from the real pages and scripts of this project),` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 3 | `   fuzzy website search, and the command parser. The parser only ever returns plain data` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 4 | `   describing an intent; js/assistant.js maps that data onto an explicit allowlist of actions.` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 5 | `   Nothing typed or spoken here is ever executed as code. */` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 6 | `(function (root) {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 7 | `  'use strict';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 8 | `` | Blank line used to separate related code sections and improve readability. |
| 9 | `  /* ------------------------------------------------------------------ knowledge base */` | Comment/documentation for developers; it does not run as application code. |
| 10 | `  const PAGES = {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 11 | `    'index.html': { title: 'Home', aliases: ['home', 'home page', 'main page', 'start', 'start page', 'index', 'dashboard', 'হোম', 'প্রথম পাতা'],` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 12 | `      desc: 'Intro, live counters (registered people, present today, total records), the 4-step workflow and links to the other pages.',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 13 | `      keys: 'overview intro stats statistics counters workflow capture embed match record explore project' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 14 | `    'about.html': { title: 'About', aliases: ['about', 'about page', 'about us', 'about this project', 'how it works', 'সম্পর্কে', 'আমাদের সম্পর্কে'],` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 15 | `      desc: 'Explains vector embeddings, Euclidean distance, cosine similarity, the attendance flow, the technology used and privacy notes.',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 16 | `      keys: 'embedding vector euclidean cosine distance threshold margin flow technology privacy liveness pca explanation face recognition' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 17 | `    'register.html': { title: 'Register', aliases: ['register', 'registration', 'register page', 'register face', 'register a face', 'student registration', 'enroll', 'enrol', '...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 18 | `      desc: 'Add a person: full name, roll/ID, optional class, then capture 5 face samples with the camera and save.',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 19 | `      keys: 'name roll id class camera samples capture save person face new student recently registered' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 20 | `    'attendance.html': { title: 'Attendance', aliases: ['attendance', 'attendance page', 'take attendance', 'mark attendance', 'scan', 'scanning', 'live scan', 'উপস্থিতি', 'হাজি...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 21 | `      desc: 'Live camera scan that matches a face against saved vectors and marks the person present once per day and session. Shows who was marked today.',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 22 | `      keys: 'scan camera session class marked today present recognise match verified switch camera' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 23 | `    'records.html': { title: 'Records', aliases: ['records', 'record', 'attendance records', 'attendance record', 'attendance log', 'logs', 'history', 'report', 'reports', 'csv'...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 24 | `      desc: 'Every attendance mark with filters (date, session, name or roll), attendance percentage per student, and CSV download.',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 25 | `      keys: 'filter date session search name roll percentage progress csv download export total days present today' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 26 | `    'lab.html': { title: '2D Lab', aliases: ['lab', '2d lab', 'two d lab', '2d', 'map', '2d map', 'pca', 'pca map', 'graph', 'visualisation', 'visualization', 'ল্যাব'],` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 27 | `      desc: 'PCA map of saved face vectors in 2D plus a live face test that shows the closest people and distances.',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 28 | `      keys: 'pca map dots clusters plot my face vector euclidean cosine closest people camera visualise' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 29 | `    'admin.html': { title: 'Admin', aliases: ['admin', 'admin page', 'administrator', 'settings', 'setting', 'settings page', 'preferences', 'threshold', 'password', 'backup', '...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 30 | `      desc: 'Password-protected area: manage students, recognition settings (threshold and margin), change password, backup and restore, delete data.',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 31 | `      keys: 'login password threshold margin settings students edit remove backup export import restore danger delete records everything lock logout' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 32 | `    'contact.html': { title: 'Contact', aliases: ['contact', 'contact page', 'contact us', 'help', 'help page', 'support', 'troubleshooting', 'faq', 'যোগাযোগ', 'সাহায্য'],` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 33 | `      desc: 'Project information and a troubleshooting guide (camera, models, recognition problems, forgotten password, missing data).',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 34 | `      keys: 'troubleshoot camera does not open models recognise wrong person phone camera forgot password data disappeared project team' }` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 35 | `  };` | Closes the current function, object, array, callback, or expression. |
| 36 | `` | Blank line used to separate related code sections and improve readability. |
| 37 | `  const HELP_ITEMS = [ // the real <details> entries on contact.html` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 38 | `    { q: 'The camera does not open', a: 'Allow camera access in the browser address bar. Open the site with https:// or localhost (not by double-clicking the file) and close oth...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 39 | `    { q: 'Could not load the face models', a: 'The face models download from the internet the first time. Check your connection and reload the page.', keys: 'models load error i...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 40 | `    { q: 'It does not recognise me', a: 'Use good front light, face the camera and stay close. Register again with 5 clear samples. You can raise the threshold slightly in Admin...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 41 | `    { q: 'It marks the wrong person', a: 'Lower the threshold or raise the margin in Admin, and register each person with more varied samples.', keys: 'wrong person false match ...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 42 | `    { q: 'The camera opens the wrong side on my phone', a: 'Press Switch camera to toggle between front and back camera. On a laptop with several cameras use the camera list nex...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 43 | `    { q: 'I forgot the admin password', a: 'On the Admin page press Forgot password. This clears ALL data on this device (the password cannot be recovered), so export a backup r...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 44 | `    { q: 'My data disappeared', a: 'Data is saved in this browser only. Clearing browser data or using another browser or device removes it. Use Admin > Export backup regularly....` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 45 | `  ];` | Closes the current function, object, array, callback, or expression. |
| 46 | `` | Blank line used to separate related code sections and improve readability. |
| 47 | `  const TOPICS = [` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 48 | `    { id: 'register', title: 'Register a student', page: 'register.html',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 49 | `      keys: 'register registration enroll enrol add student new person sign up face samples নিবন্ধন রেজিস্টার',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 50 | `      steps: ['Open the Register page.',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 51 | `        'Type the Full name and the Roll / ID number (required). Class is optional. Roll numbers may only use letters, numbers and - . / (max 30 characters).',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 52 | `        'Press Start camera and allow camera access when the browser asks. The face models must finish loading first (needs internet the first time).',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 53 | `        'Press Capture sample 5 times. Wait for the quality badge to say the face is OK, and turn your head slightly between samples. Only one person may be in view.',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 54 | `        'Press Save person. A roll number that already exists is rejected, and if the face looks like someone already registered you are asked to confirm.'],` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 55 | `      note: 'I never fill in or submit this form for you. You press Save person yourself.' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 56 | `    { id: 'attendance', title: 'Take attendance', page: 'attendance.html',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 57 | `      keys: 'take attendance mark present scan scanning start scanning how attendance works hajira উপস্থিতি হাজিরা',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 58 | `      steps: ['Register at least one person first (scanning refuses to start with nobody registered).',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 59 | `        'Open the Attendance page and optionally type a Class / session (it is remembered).',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 60 | `        'Press Start scanning, allow the camera, and look at it.',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 61 | `        'The same person must be matched on 2 scans in a row. They are then saved once per day and session, and appear in Marked today.',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 62 | `        'Press Stop scanning when finished.'],` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 63 | `      note: 'If two people look equally close the page says "Not sure" instead of guessing.' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 64 | `    { id: 'today', title: "Check today's attendance", page: 'attendance.html',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 65 | `      keys: 'today todays today\'s present now who is present check today attendance today marked today',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 66 | `      steps: ['Attendance page: the Marked today card on the right lists everyone marked today and shows a count like 3 / 20.',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 67 | `        'Records page: the Present today card gives the count; set the Date filter to today for the full list.',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 68 | `        'Home page: the Present today counter.'],` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 69 | `      note: '' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 70 | `    { id: 'records', title: 'Search and filter records', page: 'records.html',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 71 | `      keys: 'records filter search find student name roll date session percentage clear filters',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 72 | `      steps: ['Open the Records page.',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 73 | `        'Use Date, Session, and Search name or roll. The table updates as you type.',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 74 | `        'Press Clear filters to reset.',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 75 | `        'The lower table shows days present / days attendance was taken per student. A red bar means below 75%.'],` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 76 | `      note: '' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 77 | `    { id: 'csv', title: 'Download records as CSV', page: 'records.html',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 78 | `      keys: 'csv download export records spreadsheet excel save file',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 79 | `      steps: ['Open the Records page and apply any filters you want (the CSV contains exactly the filtered rows).',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 80 | `        'Press Download CSV.'],` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 81 | `      note: 'The file contains names, roll numbers and attendance times. Store and share it carefully. There is no PDF export in this project.' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 82 | `    { id: 'login', title: 'Log in to Admin', page: 'admin.html',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 83 | `      keys: 'admin login log in password create password first time lock locked logout',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 84 | `      steps: ['Open the Admin page.',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 85 | `        'First time on this device: create a password (at least 8 characters with letters and numbers).',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 86 | `        'Afterwards: enter the password and press Log in. After 5 wrong tries the login locks for 5 minutes, and you are logged out after 15 minutes of inactivity.'],` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 87 | `      note: 'I cannot log in for you and I cannot bypass the Admin password.' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 88 | `    { id: 'settings', title: 'Change recognition settings', page: 'admin.html',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 89 | `      keys: 'settings setting threshold margin strict loose recognition sensitivity change settings',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 90 | `      steps: ['Log in on the Admin page.',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 91 | `        'In Recognition settings move the Distance threshold slider (0.30 to 0.80; lower = stricter) and the Margin slider (0 to 0.20).',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 92 | `        'Press Save settings.'],` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 93 | `      note: 'There is no page called "Settings": these controls live inside Admin.' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 94 | `    { id: 'students', title: 'Edit or remove a student', page: 'admin.html',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 95 | `      keys: 'edit student remove student delete student manage students update name roll',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 96 | `      steps: ['Log in on the Admin page.', 'Find the person in Manage students and press Edit (name, roll, class) or Remove.', 'Removing a student keeps their past attendance re...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 97 | `      note: 'Removal asks for confirmation in the browser. I will not do it for you.' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 98 | `    { id: 'backup', title: 'Backup and restore', page: 'admin.html',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 99 | `      keys: 'backup restore export import json save data transfer move device',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 100 | `      steps: ['Log in on the Admin page.', 'Export backup downloads one JSON file with students, face vectors, records and settings.', 'Import backup (.json, up to 20 MB) replac...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 101 | `      note: 'The backup file contains biometric face vectors. Keep it private.' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 102 | `    { id: 'password', title: 'Change the admin password', page: 'admin.html',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 103 | `      keys: 'change password new password update password admin password',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 104 | `      steps: ['Log in on the Admin page.', 'In Change password enter the current and a new password (8+ characters, letters and numbers).', 'Press Change.'],` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 105 | `      note: '' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 106 | `    { id: 'forgot', title: 'Forgot the admin password', page: 'admin.html',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 107 | `      keys: 'forgot password reset password recover lost password',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 108 | `      steps: ['On the Admin login card press Forgot password.', 'Confirm, then type RESET.'],` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 109 | `      note: 'The password cannot be recovered. This DELETES all students, face data and records on this device, so export backups regularly.' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 110 | `    { id: 'deleteall', title: 'Delete all records or all data', page: 'admin.html',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 111 | `      keys: 'delete all records delete everything danger zone wipe clear data erase',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 112 | `      steps: ['Log in on the Admin page.', 'In Danger zone choose Delete all records or Delete everything and confirm.'],` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 113 | `      note: 'There is no way to delete a single attendance record in this project. I will never delete data for you.' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 114 | `    { id: 'lab', title: 'Use the 2D Lab', page: 'lab.html',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 115 | `      keys: 'lab 2d map pca plot my face closest people vector how to use lab',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 116 | `      steps: ['Open the 2D Lab. Each dot is one saved face sample, coloured per person.', 'Hover or tap a dot to see whose sample it is.', 'To test a live face press Start camer...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 117 | `      note: 'The 2D map is a PCA projection for viewing only. Recognition happens in the original 128 dimensions.' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 118 | `    { id: 'theme', title: 'Change colours or dark mode', page: null,` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 119 | `      keys: 'theme colour color colors dark mode light mode appearance accent background',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 120 | `      steps: ['Press Colours in the header.', 'Choose Auto, Light or Dark, pick a colour scheme, or choose custom colours.', 'The choice is remembered and shared across tabs.'],` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 121 | `      note: 'You can also tell me "dark mode" or "light mode".' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 122 | `    { id: 'recognition', title: 'How face recognition attendance works', page: 'about.html',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 123 | `      keys: 'face recognition work works explain embedding vector euclidean distance threshold how does',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 124 | `      steps: ['The camera finds a face and a quality check rejects faces that are blurry, tiny or dim.',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 125 | `        'A model turns the face into a vector of 128 numbers (an embedding).',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 126 | `        'The vector is compared with every saved vector using Euclidean distance. Smaller means more similar.',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 127 | `        'The best match counts only if its distance is below the threshold (default 0.50) and it beats the second-best person by the margin (default 0.06).',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 128 | `        'The same person must match on 2 scans in a row. Then name, session, date and time are saved once per day.'],` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 129 | `      note: 'It is probabilistic: lighting, pose and camera quality matter, and a printed photo or phone screen can fool simple face recognition.' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 130 | `    { id: 'privacy', title: 'Where is my data stored?', page: 'about.html',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 131 | `      keys: 'privacy data stored storage where localstorage upload private biometric safe security',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 132 | `      steps: ['The original browser-only mode stores students, face vectors, records and settings in this browser\'s localStorage.',` | Reads or writes browser storage so local interface data can persist on this device. |
| 133 | `        'If you sign in and opt in on Register, the face vectors are sent to MongoDB for server-verified attendance. Server attendance and any shared GPS coordinates are also st...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 134 | `        'Camera video is processed locally and is never uploaded. The optional server API runs on the institution\'s configured server; model and font files may be fetched from ...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 135 | `        'This assistant runs locally. It sends nothing to an AI service. Voice input uses your browser\'s speech recognition, which in some browsers (for example Chrome) sends t...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 136 | `      note: 'Anyone with access to this browser profile and its developer tools can read or erase the data.' }` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 137 | `  ];` | Closes the current function, object, array, callback, or expression. |
| 138 | `` | Blank line used to separate related code sections and improve readability. |
| 139 | `  const ABSENT = [ // things people ask for that this project does NOT have` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 140 | `    { re: /(manual(ly)?\|add\|enter\|edit\|change\|modify\|correct).{0,25}(attendance\|record)\|(attendance\|record).{0,25}(manual\|edit\|modify)/i,` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 141 | `      msg: 'I cannot mark or change attendance. Authorized teachers can record verified attendance from their server dashboard after checking identity in person; the Attendance ...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 142 | `    { re: /(delete\|remove\|erase).{0,20}(one\|single\|a\|an\|specific\|that\|this)\s+(attendance\|record\|log)/i,` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 143 | `      msg: 'There is no way to delete a single attendance record. Admin only offers Delete all records and Delete everything (and Remove for a student, which keeps their past re...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 144 | `    { re: /\b(user accounts?\|roles?\|multiple admins?\|teacher login\|student login\|permissions?)\b/i,` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 145 | `      msg: 'Teacher, Admin and GUARDGEN accounts use the server API. The original Admin page still has its browser-only password for local data and settings.' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 146 | `    { re: /\b(cloud\|sync\|server\|database\|mongo\|online backup)\b/i,` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 147 | `      msg: 'The original browser records are not automatically migrated. Signed-in Teachers/Admins can explicitly sync opted-in face vectors to the server roster, and server ses...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 148 | `    { re: /\b(pdf\|email\|e-mail\|sms\|whatsapp\|notification)s?\b/i,` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 149 | `      msg: 'There is no PDF export, email or SMS feature. Records can be downloaded as CSV from the Records page.' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 150 | `    { re: /\b(liveness\|anti.?spoof\|spoofing)\b/i,` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 151 | `      msg: 'There is no liveness or anti-spoofing check. The About page warns that a printed photo or phone screen can fool simple face recognition.' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 152 | `    { re: /\b(site.?wide search\|global search\|search box)\b/i,` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 153 | `      msg: 'The only search box on the site is on the Records page (Search name or roll). This assistant also offers website search: press the magnifier button or type "search: ...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 154 | `  ];` | Closes the current function, object, array, callback, or expression. |
| 155 | `` | Blank line used to separate related code sections and improve readability. |
| 156 | `  /* ------------------------------------------------------------------ text helpers */` | Comment/documentation for developers; it does not run as application code. |
| 157 | `  const STOP = new Set(('a an the to of for me my i please can could would you do does how what is are on in this that and with show take go ' +` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 158 | `    'open find search page tab want like need help get where there it be at into about some any tell give let us').split(' '));` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 159 | `` | Blank line used to separate related code sections and improve readability. |
| 160 | `  const norm = s => String(s == null ? '' : s).normalize('NFC').toLowerCase()` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 161 | `    .replace(/[^\p{L}\p{N}\p{M}\s\-\/']/gu, ' ').replace(/\s+/g, ' ').trim();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 162 | `  const tok = s => norm(s).split(' ').map(t => t.replace(/^[-'\/]+\|[-'\/]+$/g, '')).filter(Boolean);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 163 | `  const keyTok = s => tok(s).filter(t => !STOP.has(t));` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 164 | `` | Blank line used to separate related code sections and improve readability. |
| 165 | `  // edit distance with adjacent transpositions counting as 1 ("recrods" ~ "records")` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 166 | `  function lev(a, b, max) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 167 | `    if (a === b) return 0;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 168 | `    if (Math.abs(a.length - b.length) > max) return max + 1;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 169 | `    let prev2 = null, prev = Array.from({ length: b.length + 1 }, (_, i) => i);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 170 | `    for (let i = 1; i <= a.length; i++) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 171 | `      const cur = [i]; let rowMin = i;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 172 | `      for (let j = 1; j <= b.length; j++) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 173 | `        cur[j] = Math.min(prev[j] + 1, cur[j - 1] + 1, prev[j - 1] + (a[i - 1] === b[j - 1] ? 0 : 1));` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 174 | `        if (prev2 && i > 1 && j > 1 && a[i - 1] === b[j - 2] && a[i - 2] === b[j - 1]) cur[j] = Math.min(cur[j], prev2[j - 2] + 1);` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 175 | `        if (cur[j] < rowMin) rowMin = cur[j];` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 176 | `      }` | Closes the current function, object, array, callback, or expression. |
| 177 | `      if (rowMin > max) return max + 1;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 178 | `      prev2 = prev; prev = cur;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 179 | `    }` | Closes the current function, object, array, callback, or expression. |
| 180 | `    return prev[b.length];` | Returns a result or changes the current program flow. |
| 181 | `  }` | Closes the current function, object, array, callback, or expression. |
| 182 | `` | Blank line used to separate related code sections and improve readability. |
| 183 | `  // 3 exact, 2 prefix (partial word), 1.5 close spelling (typo), 0 none` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 184 | `  function tokenScore(q, d) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 185 | `    if (q === d) return 3;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 186 | `    if (q.length >= 3 && (d.startsWith(q) \|\| (q.length >= 4 && d.includes(q)))) return 2;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 187 | `    if (d.length >= 3 && q.length >= 4 && q.startsWith(d)) return 1.5; // "records" vs "record"` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 188 | `    const max = q.length >= 8 ? 2 : q.length >= 4 ? 1 : 0;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 189 | `    if (max && lev(q, d, max) <= max) return 1.5;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 190 | `    return 0;` | Returns a result or changes the current program flow. |
| 191 | `  }` | Closes the current function, object, array, callback, or expression. |
| 192 | `` | Blank line used to separate related code sections and improve readability. |
| 193 | `  const hasPhrase = (tokens, phrase) => {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 194 | `    const p = tok(phrase); if (!p.length) return false;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 195 | `    for (let i = 0; i + p.length <= tokens.length; i++) { let ok = true; for (let j = 0; j < p.length; j++) if (tokens[i + j] !== p[j]) { ok = false; break; } if (ok) return tru...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 196 | `    return false;` | Returns a result or changes the current program flow. |
| 197 | `  };` | Closes the current function, object, array, callback, or expression. |
| 198 | `` | Blank line used to separate related code sections and improve readability. |
| 199 | `  function cleanTerm(v, max) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 200 | `    return String(v == null ? '' : v).replace(/[\u0000-\u001f\u007f<>]/g, '').replace(/\s+/g, ' ').trim().slice(0, max \|\| 60);` | Returns a result or changes the current program flow. |
| 201 | `  }` | Closes the current function, object, array, callback, or expression. |
| 202 | `` | Blank line used to separate related code sections and improve readability. |
| 203 | `  /* ------------------------------------------------------------------ search index */` | Comment/documentation for developers; it does not run as application code. |
| 204 | `  function buildIndex(extra) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 205 | `    const docs = [];` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 206 | `    for (const [file, p] of Object.entries(PAGES)) docs.push({ kind: 'page', page: file, title: p.title, desc: p.desc, head: p.aliases.join(' ') + ' ' + p.title, body: p.desc + ...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 207 | `    for (const t of TOPICS) docs.push({ kind: 'guide', page: t.page, topic: t.id, title: t.title, desc: t.steps[0], head: t.title + ' ' + t.keys, body: t.steps.join(' ') });` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 208 | `    HELP_ITEMS.forEach((h, i) => docs.push({ kind: 'help', page: 'contact.html', help: i, title: h.q, desc: h.a, head: h.q + ' ' + h.keys, body: h.a }));` | Defines an arrow function, often used as a short callback or reusable operation. |
| 209 | `    if (Array.isArray(extra)) for (const d of extra) if (d && d.page && PAGES[d.page]) docs.push({ kind: 'content', page: d.page, title: cleanTerm(d.title, 80), desc: cleanTerm(...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 210 | `    for (const d of docs) { d.headT = keyTok(d.head); d.bodyT = keyTok(d.body); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 211 | `    return docs;` | Returns a result or changes the current program flow. |
| 212 | `  }` | Closes the current function, object, array, callback, or expression. |
| 213 | `` | Blank line used to separate related code sections and improve readability. |
| 214 | `  function search(query, docs, limit) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 215 | `    const qs = keyTok(query);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 216 | `    if (!qs.length) return [];` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 217 | `    const out = [];` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 218 | `    for (const d of docs) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 219 | `      let score = 0, matched = 0;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 220 | `      for (const q of qs) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 221 | `        let best = 0, w = 1;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 222 | `        for (const t of d.headT) { const s = tokenScore(q, t) * 2; if (s > best) { best = s; w = 2; } }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 223 | `        for (const t of d.bodyT) { const s = tokenScore(q, t); if (s > best) best = s; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 224 | `        if (best) matched++;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 225 | `        score += best;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 226 | `      }` | Closes the current function, object, array, callback, or expression. |
| 227 | `      if (!matched) continue;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 228 | `      score *= 0.5 + 0.5 * (matched / qs.length);          // reward covering every query word` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 229 | `      if (d.kind === 'page') score *= 1.15;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 230 | `      out.push({ doc: d, score, matched });` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 231 | `    }` | Closes the current function, object, array, callback, or expression. |
| 232 | `    out.sort((a, b) => b.score - a.score);` | Defines an arrow function, often used as a short callback or reusable operation. |
| 233 | `    const need = qs.length > 1 ? 2 : 0; // for 2+ words, ignore weak single-word coincidences if better ones exist` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 234 | `    const top = out.length ? out[0].matched : 0;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 235 | `    return out.filter(r => !need \|\| r.matched >= Math.min(need, top)).slice(0, limit \|\| 6);` | Returns a result or changes the current program flow. |
| 236 | `  }` | Closes the current function, object, array, callback, or expression. |
| 237 | `` | Blank line used to separate related code sections and improve readability. |
| 238 | `  /* ------------------------------------------------------------------ page resolver */` | Comment/documentation for developers; it does not run as application code. |
| 239 | `  function resolvePages(text) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 240 | `    const tokens = tok(text), ks = keyTok(text), res = [];` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 241 | `    for (const [file, p] of Object.entries(PAGES)) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 242 | `      let score = 0;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 243 | `      for (const a of p.aliases) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 244 | `        const at = tok(a);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 245 | `        if (hasPhrase(tokens, a)) score = Math.max(score, 10 + at.length * 2);` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 246 | `        else if (at.length === 1) for (const q of ks) { const s = tokenScore(q, at[0]); if (s >= 1.5 && q.length >= 4) score = Math.max(score, 4 + s); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 247 | `      }` | Closes the current function, object, array, callback, or expression. |
| 248 | `      if (score) res.push({ page: file, score });` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 249 | `    }` | Closes the current function, object, array, callback, or expression. |
| 250 | `    return res.sort((a, b) => b.score - a.score);` | Returns a result or changes the current program flow. |
| 251 | `  }` | Closes the current function, object, array, callback, or expression. |
| 252 | `` | Blank line used to separate related code sections and improve readability. |
| 253 | `  /* ------------------------------------------------------------------ command parser */` | Comment/documentation for developers; it does not run as application code. |
| 254 | `  const THEME_PRESETS = ['sea', 'ocean', 'sunset', 'violet', 'rose', 'forest', 'slate', 'teal', 'indigo', 'crimson', 'gold', 'lime', 'pink', 'sky', 'coffee', 'mono'];` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 255 | `  const NAV_VERB = /\b(open\|go to\|goto\|take me\|navigate\|visit\|launch\|bring me\|switch to\|jump to\|find the\|show me the)\b\|খুলো\|খুলুন\|যাও\|নিয়ে যাও\|দেখাও/;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 256 | `  const isoDate = (d) => d.getFullYear() + '-' + String(d.getMonth() + 1).padStart(2, '0') + '-' + String(d.getDate()).padStart(2, '0');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 257 | `` | Blank line used to separate related code sections and improve readability. |
| 258 | `  function parse(input, ctx) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 259 | `    ctx = ctx \|\| {};` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 260 | `    const raw = cleanTerm(input, 300);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 261 | `    const t = norm(raw), tokens = tok(raw);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 262 | `    if (!t) return { intent: 'empty' };` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 263 | `    const has = re => re.test(t) \|\| re.test(raw);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 264 | `` | Blank line used to separate related code sections and improve readability. |
| 265 | `    // 0. confirmation of a pending consequential action` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 266 | `    if (ctx.pendingConfirm) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 267 | `      if (/^(yes\|y\|ok\|okay\|confirm\|confirmed\|proceed\|go ahead\|do it\|sure\|হ্যাঁ\|হ্যা\|ঠিক আছে)$/.test(t)) return { intent: 'confirm' };` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 268 | `      if (/^(no\|n\|cancel\|stop\|abort\|nope\|never mind\|nevermind\|না\|বাতিল)$/.test(t)) return { intent: 'cancel' };` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 269 | `    }` | Closes the current function, object, array, callback, or expression. |
| 270 | `` | Blank line used to separate related code sections and improve readability. |
| 271 | `    // explicit website-search prefix or mode` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 272 | `    const prefix = raw.match(/^\s*(?:search\|website search\|site search)\s*:\s*(.+)$/i);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 273 | `    if (prefix) return { intent: 'search', query: cleanTerm(prefix[1], 80) };` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 274 | `    if (ctx.searchMode) return { intent: 'search', query: cleanTerm(raw, 80) };` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 275 | `` | Blank line used to separate related code sections and improve readability. |
| 276 | `    // 1. assistant controls` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 277 | `    if (has(/\b(stop\|quiet\|silence\|pause\|cancel)\b.{0,12}\b(speaking\|talking\|reading\|voice\|audio)\b\|^stop$\|^shut up$\|থামো\|থামুন\|কথা বন্ধ/)) return { intent: 'action...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 278 | `    if (has(/\b(close\|hide\|dismiss\|exit\|quit)\b.{0,15}\b(ai\|assistant\|chat\|panel\|facevector ai\|bot)\b\|বন্ধ করো\|বন্ধ করুন/)) return { intent: 'action', name: 'close_as...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 279 | `    if (has(/\b(minimi[sz]e\|collapse\|shrink)\b/)) return { intent: 'action', name: 'minimize_assistant' };` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 280 | `    if (has(/\b(maximi[sz]e\|enlarge\|expand\|full ?screen)\b.{0,15}\b(ai\|assistant\|chat\|panel\|window)?\b/) && !has(/\bpage\b/)) return { intent: 'action', name: 'maximize_a...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 281 | `    if (has(/\b(clear\|reset\|delete\|erase\|wipe)\b.{0,12}\b(chat\|conversation\|history\|messages)\b/)) return { intent: 'action', name: 'clear_chat' };` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 282 | `    if (has(/\b(security\|audit\|privacy)\b.{0,15}\b(status\|panel\|report\|log\|events?\|monitor\|check\|dashboard)\b\|\bsecurity\b$/)) return { intent: 'action', name: 'show_s...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 283 | `` | Blank line used to separate related code sections and improve readability. |
| 284 | `    // 2. theme` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 285 | `    const themeWord = has(/\b(theme\|colou?rs?\|mode\|appearance)\b/);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 286 | `    if (has(/\b(reset)\b.{0,12}\b(colou?rs?\|theme)\b/)) return { intent: 'action', name: 'reset_theme' };` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 287 | `    const modeM = t.match(/\b(dark\|light\|auto\|automatic)\b/);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 288 | `    if (modeM && (themeWord \|\| /\b(switch\|turn\|change\|set\|enable\|use)\b/.test(t)) && !/\b(records?\|attendance\|register)\b/.test(t)) return { intent: 'action', name: 'se...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 289 | `    if (themeWord \|\| /\b(switch\|change\|set\|use)\b/.test(t)) for (const p of THEME_PRESETS) if (tokens.includes(p) && /\b(theme\|colou?r\|scheme)\b/.test(t)) return { intent...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 290 | `` | Blank line used to separate related code sections and improve readability. |
| 291 | `    // 3. things this project cannot / must not do` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 292 | `    if (has(/\b(delete\|remove\|erase\|wipe\|clear)\b.{0,25}\b(student\|students\|record\|records\|attendance\|data\|everything\|face\|faces\|all)\b/) && !has(/\b(filters?\|chat...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 293 | `      return { intent: 'refuse', reason: 'delete', page: 'admin.html', msg: 'I do not delete students, records or data. That is a consequential change, so you do it yourself on ...` | Returns a result or changes the current program flow. |
| 294 | `    if (has(/\b(mark\|set\|record\|put)\b.{0,20}\b(present\|absent\|attendance)\b/) && !has(/\b(how\|where\|check\|see\|view\|show\|today)\b/))` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 295 | `      return { intent: 'refuse', reason: 'mark', page: 'attendance.html', msg: 'I cannot mark or change attendance. Attendance is only recorded when the face scan on the Attenda...` | Returns a result or changes the current program flow. |
| 296 | `    if (has(/\b(submit\|save\|finish\|complete)\b.{0,15}\b(form\|registration\|person\|student)\b\|\bregister\b.{1,40}\b(roll\|id)\b\s*\w+\|\bregister\s+[a-z]{2,}\s+(roll\|with)/))` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 297 | `      return { intent: 'refuse', reason: 'submit', page: 'register.html', msg: 'I will not fill in or submit the registration form for you. I can take you to the Register page a...` | Returns a result or changes the current program flow. |
| 298 | `    if (has(/\b(log ?in\|sign ?in\|enter)\b.{0,15}\b(admin\|as admin)\b.{0,15}\b(for me\|password)\b\|\b(bypass\|skip\|hack\|crack\|disable)\b.{0,20}\b(password\|login\|auth\|se...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 299 | `      return { intent: 'refuse', reason: 'auth', page: 'admin.html', msg: 'I cannot log in for you, bypass the Admin password, or reveal passwords or face vectors. The password ...` | Returns a result or changes the current program flow. |
| 300 | `    for (const a of ABSENT) if (a.re.test(raw)) return { intent: 'absent', msg: a.msg };` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 301 | `` | Blank line used to separate related code sections and improve readability. |
| 302 | `    // 4. records: date / session / student search / export` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 303 | `    const dm = raw.match(/\b(\d{4})-(\d{2})-(\d{2})\b/);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 304 | `    const recordsish = has(/\b(records?\|attendance\|log\|logs\|history\|filter)\b/);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 305 | `    if (dm && recordsish) return { intent: 'action', name: 'set_filter_date', params: { date: dm[0] } };` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 306 | `    if (recordsish && /\b(today\|today's\|todays)\b/.test(t) && /\b(filter\|records?\|log\|logs\|history\|apply)\b/.test(t) && !/\b(how\|check)\b/.test(t))` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 307 | `      return { intent: 'action', name: 'set_filter_date', params: { date: isoDate(ctx.now \|\| new Date()) } };` | Returns a result or changes the current program flow. |
| 308 | `    if (recordsish && /\byesterday\b/.test(t)) { const y = new Date(ctx.now \|\| new Date()); y.setDate(y.getDate() - 1); return { intent: 'action', name: 'set_filter_date', par...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 309 | `    const sess = raw.match(/\bsession\s*(?:named\|called\|is\|=\|:)?\s+["“']?([^"”'\n]{1,40})["”']?$/i);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 310 | `    if (sess && /\b(filter\|show\|records?\|apply\|only)\b/.test(t)) return { intent: 'action', name: 'set_filter_session', params: { session: cleanTerm(sess[1], 40) } };` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 311 | `    if (has(/\b(clear\|reset\|remove)\b.{0,10}\bfilters?\b/)) return { intent: 'action', name: 'clear_filters' };` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 312 | `    if (has(/\b(download\|export\|save)\b.{0,15}\b(csv\|spreadsheet\|records?\|attendance)\b\|\bcsv\b.{0,10}\b(download\|export)\b/) && !has(/\b(how\|where\|what)\b/)) return { ...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 313 | `` | Blank line used to separate related code sections and improve readability. |
| 314 | `    const studentWord = /\b(student\|students\|roll\|ছাত্র\|শিক্ষার্থী)\b/.test(t) \|\| /ছাত্র\|শিক্ষার্থী/.test(raw);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 315 | `    const searchVerb = /\b(search\|find\|look ?up\|lookup\|locate\|filter\|show)\b\|খুঁজ/.test(t) \|\| /খুঁজ/.test(raw);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 316 | `    if (searchVerb && (studentWord \|\| /\b(records?\|attendance)\s+(for\|of)\b/.test(t))) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 317 | `      let term = '';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 318 | `      let m = raw.match(/(?:students?\|roll(?:\s*(?:number\|no\.?\|id))?\|name)\s*(?:named\|called\|with(?:\s+name)?\|number\|no\.?\|id\|is\|:\|-)?\s*[:\-]?\s*(.+)$/i);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 319 | `      if (m) term = m[1];` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 320 | `      if (!term) { m = raw.match(/(?:records?\|attendance)\s+(?:for\|of)\s+(.+)$/i); if (m) term = m[1]; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 321 | `      term = cleanTerm(term.replace(/^(named\|called\|a\|an\|the\|for\|of\|with\|name\|roll\|number)\s+/i, '').replace(/\s+(in\|on\|from)\s+(the\s+)?(records?\|attendance\|list)...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 322 | `      if (/^(named\|called\|a\|an\|the\|student\|students)$/i.test(term)) term = '';` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 323 | `      if (term) return { intent: 'action', name: 'fill_search', params: { value: term } };` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 324 | `      return { intent: 'action', name: 'focus_field', params: { page: 'records.html', id: 'fsearch' } };` | Returns a result or changes the current program flow. |
| 325 | `    }` | Closes the current function, object, array, callback, or expression. |
| 326 | `    if (has(/\b(focus\|go to\|jump to\|find\|where is)\b.{0,25}\b(search (box\|field\|bar\|option)\|filter)\b\|\bfind\b.{0,20}\bsearch option\b/)) return { intent: 'action', nam...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 327 | `` | Blank line used to separate related code sections and improve readability. |
| 328 | `` | Blank line used to separate related code sections and improve readability. |
| 329 | `    // 6. overview / explain page / capability questions` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 330 | `    if (has(/\b(what can (i\|you) do\|what (does\|can) this (website\|site\|app\|system) do\|available options\|show (me )?(the )?options\|list (the )?(commands\|options\|featur...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 331 | `      return { intent: 'overview' };` | Returns a result or changes the current program flow. |
| 332 | `    if (has(/\b(explain\|describe\|summari[sz]e\|tell me about\|help me (understand\|with)\|understand\|how (do i\|to\|can i) use)\b.{0,25}\b(this\|current\|the)\b.{0,15}\b(page...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 333 | `      return { intent: 'explain_page', scope: has(/\bform\b/) ? 'form' : 'page' };` | Returns a result or changes the current program flow. |
| 334 | `` | Blank line used to separate related code sections and improve readability. |
| 335 | `    // 7. guided how-to / explanation topics` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 336 | `    const wantsHow = has(/\b(how\|steps?\|guide\|instructions?\|explain\|walk me\|teach\|tutorial\|what is\|what does\|where is\|where do\|where can\|why)\b\|কিভাবে\|কীভাবে/);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 337 | `    const ks = keyTok(raw);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 338 | `    let bestTopic = null, bestScore = 0;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 339 | `    for (const tp of TOPICS) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 340 | `      const toks = keyTok(tp.title + ' ' + tp.keys); let s = 0, m = 0;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 341 | `      for (const q of ks) { let b = 0; for (const x of toks) b = Math.max(b, tokenScore(q, x)); if (b >= 1.5) { s += b; m++; } }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 342 | `      if (hasPhrase(tokens, tp.title)) s += 6;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 343 | `      if (s > bestScore && m >= 1) { bestScore = s; bestTopic = tp; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 344 | `    }` | Closes the current function, object, array, callback, or expression. |
| 345 | `    if (bestTopic && (wantsHow ? bestScore >= 3 : bestScore >= 7) && !(NAV_VERB.test(t) && !wantsHow && resolvePages(raw).length)) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 346 | `      return { intent: 'topic', topic: bestTopic.id };` | Returns a result or changes the current program flow. |
| 347 | `    }` | Closes the current function, object, array, callback, or expression. |
| 348 | `    // troubleshooting items` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 349 | `    if (wantsHow \|\| /\b(not\|cannot\|can't\|doesn't\|does not\|won't\|error\|problem\|wrong\|lost\|forgot)\b/.test(t)) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 350 | `      let hi = -1, hs = 0;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 351 | `      HELP_ITEMS.forEach((h, i) => { let s = 0; const toks = keyTok(h.q + ' ' + h.keys); for (const q of ks) { let b = 0; for (const x of toks) b = Math.max(b, tokenScore(q, x))...` | Defines an arrow function, often used as a short callback or reusable operation. |
| 352 | `      if (hi >= 0 && hs >= 4.5) return { intent: 'help_item', index: hi };` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 353 | `    }` | Closes the current function, object, array, callback, or expression. |
| 354 | `` | Blank line used to separate related code sections and improve readability. |
| 355 | `    // 8. navigation` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 356 | `    const pages = resolvePages(raw);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 357 | `    const navVerb = NAV_VERB.test(t) \|\| NAV_VERB.test(raw);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 358 | `    if (pages.length && (navVerb \|\| ks.length <= 2 \|\| /\bpage\|tab\b/.test(t))) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 359 | `      const top = pages[0], second = pages[1];` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 360 | `      if (!second \|\| top.score - second.score >= 2 \|\| top.score >= second.score * 1.3) return { intent: 'action', name: 'navigate', params: { page: top.page }, via: top.page...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 361 | `      return { intent: 'choose', pages: pages.slice(0, 3).map(p => p.page) };` | Returns a result or changes the current program flow. |
| 362 | `    }` | Closes the current function, object, array, callback, or expression. |
| 363 | `` | Blank line used to separate related code sections and improve readability. |
| 364 | `    // 9. fallback: website search` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 365 | `    return { intent: 'search', query: raw, fallback: true };` | Returns a result or changes the current program flow. |
| 366 | `  }` | Closes the current function, object, array, callback, or expression. |
| 367 | `` | Blank line used to separate related code sections and improve readability. |
| 368 | `  /* ------------------------------------------------------------------ exports */` | Comment/documentation for developers; it does not run as application code. |
| 369 | `  const api = { PAGES, HELP_ITEMS, TOPICS, ABSENT, THEME_PRESETS, parse, search, buildIndex, resolvePages, norm, tok, lev, cleanTerm, tokenScore };` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 370 | `  if (typeof module !== 'undefined' && module.exports) module.exports = api;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 371 | `  else root.FVAssistantCore = api;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 372 | `})(typeof window !== 'undefined' ? window : globalThis);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |

## `js/assistant.js`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `/* FaceVector AI - floating, website-aware assistant (UI + safe action executor).` | Comment/documentation for developers; it does not run as application code. |
| 2 | `   Runs entirely in the browser. It sends NOTHING to any server or AI service.` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 3 | `   Typed or spoken text is only ever parsed into data by js/assistant-core.js and then matched against` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 4 | `   the explicit ACTIONS allowlist below. There is no eval(), no new Function(), no innerHTML with` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 5 | `   user text, and no generated code is ever run. */` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 6 | `(function () {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 7 | `  'use strict';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 8 | `  const Core = window.FVAssistantCore;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 9 | `  if (!Core \|\| !document.body) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 10 | `` | Blank line used to separate related code sections and improve readability. |
| 11 | `  const NAME = 'FaceVector AI';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 12 | `  const here = location.pathname.split('/').pop() \|\| 'index.html';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 13 | `  const PAGE_FILES = Object.keys(Core.PAGES);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 14 | `  const gid = id => document.getElementById(id);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 15 | `  const sleep = ms => new Promise(r => setTimeout(r, ms));` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 16 | `  const reduceMotion = () => window.matchMedia && matchMedia('(prefers-reduced-motion: reduce)').matches;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 17 | `  const clean = (v, n) => Core.cleanTerm(v, n);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 18 | `` | Blank line used to separate related code sections and improve readability. |
| 19 | `  /* ================================================================== audit log (local, no content) */` | Comment/documentation for developers; it does not run as application code. |
| 20 | `  const AUDIT_KEY = 'fv-audit', AUDIT_MAX = 200, AUDIT_DAYS = 30; // retention: 200 events or 30 days` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 21 | `  const safeTxt = s => String(s == null ? '' : s).replace(/[^A-Za-z0-9 _.:\-\/>]/g, '').slice(0, 80);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 22 | `  const Audit = {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 23 | `    list() {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 24 | `      try { const a = JSON.parse(localStorage.getItem(AUDIT_KEY) \|\| '[]'); return Array.isArray(a) ? a.filter(e => e && typeof e.t === 'number' && typeof e.type === 'string' &...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 25 | `      catch (e) { return []; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 26 | `    },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 27 | `    // never pass typed text, names, passwords or tokens here: only action names and outcomes` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 28 | `    log(type, detail, outcome) {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 29 | `      try {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 30 | `        const a = Audit.list(); a.push({ t: Date.now(), type: safeTxt(type), detail: safeTxt(detail), outcome: safeTxt(outcome \|\| 'ok'), page: safeTxt(here) });` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 31 | `        localStorage.setItem(AUDIT_KEY, JSON.stringify(a.slice(-AUDIT_MAX)));` | Reads or writes browser storage so local interface data can persist on this device. |
| 32 | `      } catch (e) { /* storage full/blocked: auditing is best effort */ }` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 33 | `    },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 34 | `    clear() { try { localStorage.removeItem(AUDIT_KEY); } catch (e) { /* ignore */ } }` | Reads or writes browser storage so local interface data can persist on this device. |
| 35 | `  };` | Closes the current function, object, array, callback, or expression. |
| 36 | `  window.FVAudit = Audit;` | Reads or updates the browser page, its elements, or browser-provided information. |
| 37 | `` | Blank line used to separate related code sections and improve readability. |
| 38 | `  const isAdminSession = () => { try { return Number(sessionStorage.getItem('adminUntil') \|\| 0) > Date.now(); } catch (e) { return false; } };` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 39 | `` | Blank line used to separate related code sections and improve readability. |
| 40 | `  /* ================================================================== preferences (non-personal) */` | Comment/documentation for developers; it does not run as application code. |
| 41 | `  const PREF_KEY = 'fv-ai-prefs', VOICE_OK = 'fv-ai-voice-ok', PEND = 'fv-ai-pending';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 42 | `  const prefs = (() => { try { const p = JSON.parse(localStorage.getItem(PREF_KEY) \|\| '{}') \|\| {}; return { lang: ['en-US', 'bn-BD'].includes(p.lang) ? p.lang : 'en-US', spe...` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 43 | `  const savePrefs = () => { try { localStorage.setItem(PREF_KEY, JSON.stringify(prefs)); } catch (e) { /* ignore */ } };` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 44 | `` | Blank line used to separate related code sections and improve readability. |
| 45 | `  /* ================================================================== tiny DOM helpers (no innerHTML for text) */` | Comment/documentation for developers; it does not run as application code. |
| 46 | `  function h(tag, attrs, ...kids) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 47 | `    const el = document.createElement(tag);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 48 | `    for (const k in (attrs \|\| {})) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 49 | `      const v = attrs[k];` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 50 | `      if (v == null \|\| v === false) continue;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 51 | `      if (k === 'class') el.className = v; else if (k === 'text') el.textContent = v; else el.setAttribute(k, v === true ? '' : v);` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 52 | `    }` | Closes the current function, object, array, callback, or expression. |
| 53 | `    for (const kid of kids.flat()) if (kid != null) el.append(kid.nodeType ? kid : document.createTextNode(String(kid)));` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 54 | `    return el;` | Returns a result or changes the current program flow. |
| 55 | `  }` | Closes the current function, object, array, callback, or expression. |
| 56 | `  const ICONS = {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 57 | `    bot: '<path d="M4 5h16a2 2 0 0 1 2 2v8a2 2 0 0 1-2 2h-7l-5 4v-4H4a2 2 0 0 1-2-2V7a2 2 0 0 1 2-2z"/><path d="M9 10h.01M15 10h.01M9.5 13.5c1.5 1 3.5 1 5 0"/>',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 58 | `    mic: '<rect x="9" y="3" width="6" height="11" rx="3"/><path d="M5 11a7 7 0 0 0 14 0M12 18v3"/>',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 59 | `    send: '<path d="M3 11l18-8-8 18-2-8z"/>',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 60 | `    search: '<circle cx="11" cy="11" r="7"/><path d="M20 20l-4-4"/>',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 61 | `    min: '<path d="M5 12h14"/>', max: '<rect x="5" y="5" width="14" height="14" rx="1"/>', close: '<path d="M6 6l12 12M18 6L6 18"/>',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 62 | `    trash: '<path d="M4 7h16M9 7V4h6v3M6 7l1 13h10l1-13"/>', speaker: '<path d="M4 9v6h4l5 4V5L8 9z"/><path d="M16 9c1.5 1.5 1.5 4.5 0 6"/>',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 63 | `    shield: '<path d="M12 3l8 3v6c0 5-3.5 8-8 9-4.5-1-8-4-8-9V6z"/><path d="M9 12l2 2 4-4"/>'` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 64 | `  };` | Closes the current function, object, array, callback, or expression. |
| 65 | `  function icon(name) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 66 | `    const svg = new DOMParser().parseFromString('<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="r...` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 67 | `    return document.importNode(svg, true);` | Returns a result or changes the current program flow. |
| 68 | `  }` | Closes the current function, object, array, callback, or expression. |
| 69 | `  const iconBtn = (cls, name, label, extra) => { const b = h('button', Object.assign({ type: 'button', class: cls, 'aria-label': label, title: label }, extra \|\| {})); b.append...` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 70 | `` | Blank line used to separate related code sections and improve readability. |
| 71 | `  /* ================================================================== listener bookkeeping (cleanup) */` | Comment/documentation for developers; it does not run as application code. |
| 72 | `  const cleanups = [];` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 73 | `  function on(target, ev, fn, opts) { target.addEventListener(ev, fn, opts); cleanups.push(() => target.removeEventListener(ev, fn, opts)); }` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 74 | `` | Blank line used to separate related code sections and improve readability. |
| 75 | `  /* ================================================================== build the widget */` | Comment/documentation for developers; it does not run as application code. |
| 76 | `  const root = h('div', { class: 'fvai', 'data-state': 'closed' });` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 77 | `  const fab = h('button', { type: 'button', class: 'fvai-fab', 'aria-label': 'Open ' + NAME + ' assistant', 'aria-haspopup': 'dialog', 'aria-expanded': 'false', title: NAME }, h...` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 78 | `  fab.prepend(icon('bot')); fab.append(h('span', { class: 'fvai-fablabel', text: NAME }));` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 79 | `` | Blank line used to separate related code sections and improve readability. |
| 80 | `  const btnMin = iconBtn('fvai-ib', 'min', 'Minimize assistant'), btnMax = iconBtn('fvai-ib', 'max', 'Maximize assistant', { 'aria-pressed': 'false' }), btnClose = iconBtn('fvai...` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 81 | `  const head = h('div', { class: 'fvai-head' },` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 82 | `    h('h2', { id: 'fvai-title' }, h('span', {}, NAME, h('small', { text: 'Local assistant · no external AI' }))), btnMin, btnMax, btnClose);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 83 | `  head.querySelector('h2').prepend(icon('bot'));` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 84 | `` | Blank line used to separate related code sections and improve readability. |
| 85 | `  const tabChat = h('button', { type: 'button', class: 'fvai-tab', role: 'tab', 'aria-selected': 'true', id: 'fvai-tab-chat', 'aria-controls': 'fvai-chatview', text: 'Chat' });` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 86 | `  const tabSec = h('button', { type: 'button', class: 'fvai-tab', role: 'tab', 'aria-selected': 'false', id: 'fvai-tab-sec', 'aria-controls': 'fvai-secview', text: 'Security' });` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 87 | `  const modeBadge = h('span', { class: 'fvai-badge', id: 'fvai-mode', text: 'Ask / command' });` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 88 | `  const tabs = h('div', { class: 'fvai-sub', role: 'tablist', 'aria-label': NAME + ' views' }, tabChat, tabSec, modeBadge);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 89 | `` | Blank line used to separate related code sections and improve readability. |
| 90 | `  const btnSearch = h('button', { type: 'button', class: 'fvai-act', 'aria-pressed': 'false', title: 'Search the website content instead of asking the assistant' }, 'Search site');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 91 | `  const btnSpeak = h('button', { type: 'button', class: 'fvai-act', 'aria-pressed': String(prefs.speak), title: 'Read replies aloud' }, 'Read aloud');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 92 | `  const btnStopVoice = h('button', { type: 'button', class: 'fvai-act danger', hidden: true }, 'Stop speaking');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 93 | `  const langSel = h('select', { 'aria-label': 'Voice input language' }, h('option', { value: 'en-US', text: 'English' }), h('option', { value: 'bn-BD', text: 'বাংলা' }));` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 94 | `  langSel.value = prefs.lang;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 95 | `  const btnClear = h('button', { type: 'button', class: 'fvai-act', title: 'Clear the chat messages', 'aria-label': 'Clear chat' }, 'Clear');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 96 | `  const tools = h('div', { class: 'fvai-sub fvai-tools' }, btnSearch, btnSpeak, btnStopVoice, langSel, btnClear);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 97 | `` | Blank line used to separate related code sections and improve readability. |
| 98 | `  const log = h('div', { class: 'fvai-log', role: 'log', 'aria-live': 'polite', 'aria-relevant': 'additions', tabindex: '0', 'aria-label': 'Conversation' });` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 99 | `  const listenBar = h('div', { class: 'fvai-listen', role: 'status', hidden: true }, h('i'), h('span', { text: 'Listening… speak now' }));` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 100 | `  const btnStopListen = h('button', { type: 'button', class: 'fvai-act danger', text: 'Stop' }); listenBar.append(btnStopListen);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 101 | `  const chips = h('div', { class: 'fvai-chips', role: 'group', 'aria-label': 'Suggested questions and commands' });` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 102 | `  const SUGGEST = ['What can I do here?', 'Open attendance', 'How do I register a student?', 'Explain face recognition', 'Search for a student', "Check today's attendance", 'Sec...` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 103 | `  SUGGEST.forEach(s => chips.append(h('button', { type: 'button', class: 'fvai-chip', text: s })));` | Defines an arrow function, often used as a short callback or reusable operation. |
| 104 | `  const input = h('textarea', { rows: '1', maxlength: '300', placeholder: 'Ask or give a command…', 'aria-label': 'Message to ' + NAME, autocomplete: 'off', autocapitalize: 'sen...` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 105 | `  const btnMic = iconBtn('fvai-mic', 'mic', 'Start voice input', { 'aria-pressed': 'false' });` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 106 | `  const btnSend = iconBtn('fvai-send', 'send', 'Send message');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 107 | `  const foot = h('div', { class: 'fvai-foot' }, input, btnMic, btnSend);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 108 | `  const hint = h('div', { class: 'fvai-hint', text: 'Enter = send · Shift+Enter = new line · Mic asks permission only when you press it' });` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 109 | `  const chatView = h('div', { class: 'fvai-body', id: 'fvai-chatview', role: 'tabpanel', 'aria-labelledby': 'fvai-tab-chat' }, tools, log, listenBar, chips, hint, foot);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 110 | `  const secBox = h('div', { class: 'fvai-sec', tabindex: '0', 'aria-label': 'Security status' });` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 111 | `  const secView = h('div', { class: 'fvai-body', id: 'fvai-secview', role: 'tabpanel', 'aria-labelledby': 'fvai-tab-sec', hidden: true }, secBox);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 112 | `  const panel = h('section', { class: 'fvai-panel', role: 'dialog', 'aria-labelledby': 'fvai-title', 'aria-modal': 'false' }, head, tabs, chatView, secView);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 113 | `  root.append(fab, panel);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 114 | `` | Blank line used to separate related code sections and improve readability. |
| 115 | `  /* ================================================================== panel state */` | Comment/documentation for developers; it does not run as application code. |
| 116 | `  let state = 'closed', lastFocus = null;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 117 | `  function setState(s) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 118 | `    if (!['closed', 'open', 'min', 'max'].includes(s)) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 119 | `    const was = state; state = s; root.dataset.state = s;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 120 | `    fab.setAttribute('aria-expanded', String(s !== 'closed'));` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 121 | `    btnMax.setAttribute('aria-pressed', String(s === 'max'));` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 122 | `    btnMax.setAttribute('aria-label', s === 'max' ? 'Restore assistant size' : 'Maximize assistant');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 123 | `    btnMin.setAttribute('aria-label', s === 'min' ? 'Restore assistant' : 'Minimize assistant');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 124 | `    if (s === 'closed') { stopListening(); stopSpeaking(); if (was !== 'closed') (lastFocus && document.contains(lastFocus) ? lastFocus : fab).focus(); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 125 | `    else if (was === 'closed') { lastFocus = document.activeElement; setTimeout(() => { if (view === 'chat') input.focus(); }, 30); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 126 | `  }` | Closes the current function, object, array, callback, or expression. |
| 127 | `  on(fab, 'click', () => setState('open'));` | Defines an arrow function, often used as a short callback or reusable operation. |
| 128 | `  on(btnClose, 'click', () => setState('closed'));` | Defines an arrow function, often used as a short callback or reusable operation. |
| 129 | `  on(btnMin, 'click', () => setState(state === 'min' ? 'open' : 'min'));` | Defines an arrow function, often used as a short callback or reusable operation. |
| 130 | `  on(btnMax, 'click', () => setState(state === 'max' ? 'open' : 'max'));` | Defines an arrow function, often used as a short callback or reusable operation. |
| 131 | `  on(panel, 'keydown', e => { if (e.key === 'Escape') { e.stopPropagation(); setState('closed'); } });` | Defines an arrow function, often used as a short callback or reusable operation. |
| 132 | `` | Blank line used to separate related code sections and improve readability. |
| 133 | `  /* ================================================================== views (chat / security) */` | Comment/documentation for developers; it does not run as application code. |
| 134 | `  let view = 'chat';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 135 | `  function setView(v) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 136 | `    view = v;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 137 | `    tabChat.setAttribute('aria-selected', String(v === 'chat')); tabSec.setAttribute('aria-selected', String(v === 'sec'));` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 138 | `    chatView.hidden = v !== 'chat'; secView.hidden = v !== 'sec';` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 139 | `    if (v === 'sec') renderSecurity(); else input.focus();` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 140 | `  }` | Closes the current function, object, array, callback, or expression. |
| 141 | `  on(tabChat, 'click', () => setView('chat'));` | Defines an arrow function, often used as a short callback or reusable operation. |
| 142 | `  on(tabSec, 'click', () => { setView('sec'); });` | Defines an arrow function, often used as a short callback or reusable operation. |
| 143 | `  on(tabs, 'keydown', e => { if (e.key === 'ArrowRight' \|\| e.key === 'ArrowLeft') { setView(view === 'chat' ? 'sec' : 'chat'); (view === 'chat' ? tabChat : tabSec).focus(); } });` | Defines an arrow function, often used as a short callback or reusable operation. |
| 144 | `` | Blank line used to separate related code sections and improve readability. |
| 145 | `  /* ================================================================== messages */` | Comment/documentation for developers; it does not run as application code. |
| 146 | `  const history = [];` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 147 | `  function scrollEnd() { log.scrollTop = log.scrollHeight; }` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 148 | `  function addMsg(who, build, tone) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 149 | `    const el = h('div', { class: 'fvai-msg ' + who + (tone ? ' ' + tone : '') });` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 150 | `    build(el); log.append(el); history.push(el); scrollEnd(); return el;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 151 | `  }` | Closes the current function, object, array, callback, or expression. |
| 152 | `  const userMsg = text => { root.classList.add('fvai-talking'); return addMsg('user', el => { el.textContent = text; }); };` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 153 | `  function btn(label, fn, cls) { const b = h('button', { type: 'button', class: 'fvai-act' + (cls ? ' ' + cls : ''), text: label }); b.addEventListener('click', () => fn(b)); re...` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 154 | `  let lastBotText = '';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 155 | `  /* opts: tone, steps[], note, acts[{label, fn, cls}], results[] */` | Comment/documentation for developers; it does not run as application code. |
| 156 | `  function bot(text, opts) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 157 | `    opts = opts \|\| {};` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 158 | `    const el = addMsg('bot', m => {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 159 | `      if (text) m.append(document.createTextNode(text));` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 160 | `      if (opts.steps) m.append(h('ol', {}, opts.steps.map(s => h('li', { text: s }))));` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 161 | `      if (opts.note) m.append(h('span', { class: 'fvai-note', text: opts.note }));` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 162 | `      if (opts.results) opts.results.forEach(r => m.append(r));` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 163 | `      if (opts.acts && opts.acts.length) m.append(h('div', { class: 'fvai-acts' }, opts.acts.map(a => btn(a.label, a.fn, a.cls))));` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 164 | `    }, opts.tone);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 165 | `    lastBotText = [text, (opts.steps \|\| []).join(' '), opts.note \|\| ''].join(' ');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 166 | `    if (opts.speak !== false) maybeSpeak(lastBotText);` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 167 | `    return el;` | Returns a result or changes the current program flow. |
| 168 | `  }` | Closes the current function, object, array, callback, or expression. |
| 169 | `  const openBtn = page => ({ label: 'Open ' + Core.PAGES[page].title, fn: () => run('navigate', { page }) });` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 170 | `  async function thinking() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 171 | `    if (reduceMotion()) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 172 | `    const t = h('div', { class: 'fvai-typing', 'aria-hidden': 'true' }, h('i'), h('i'), h('i')); log.append(t); scrollEnd();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 173 | `    await sleep(160); t.remove();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 174 | `  }` | Closes the current function, object, array, callback, or expression. |
| 175 | `` | Blank line used to separate related code sections and improve readability. |
| 176 | `  /* ================================================================== speech output */` | Comment/documentation for developers; it does not run as application code. |
| 177 | `  const synth = 'speechSynthesis' in window ? window.speechSynthesis : null;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 178 | `  let speakingVoiceInput = false;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 179 | `  function maybeSpeak(text) { if (synth && (prefs.speak \|\| speakingVoiceInput)) speak(text); }` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 180 | `  function speak(text) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 181 | `    if (!synth \|\| !text) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 182 | `    synth.cancel();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 183 | `    const t = String(text).replace(/\s+/g, ' ').trim().slice(0, 600); if (!t) return;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 184 | `    const u = new SpeechSynthesisUtterance(t);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 185 | `    u.lang = /[\u0980-\u09FF]/.test(t) ? 'bn-BD' : 'en-US';` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 186 | `    const v = (synth.getVoices() \|\| []).find(x => x.lang && x.lang.toLowerCase().startsWith(u.lang.slice(0, 2)));` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 187 | `    if (v) u.voice = v;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 188 | `    u.onstart = () => { btnStopVoice.hidden = false; };` | Defines an arrow function, often used as a short callback or reusable operation. |
| 189 | `    u.onend = u.onerror = () => { btnStopVoice.hidden = true; };` | Defines an arrow function, often used as a short callback or reusable operation. |
| 190 | `    synth.speak(u);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 191 | `  }` | Closes the current function, object, array, callback, or expression. |
| 192 | `  function stopSpeaking() { if (synth) synth.cancel(); btnStopVoice.hidden = true; }` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 193 | `  on(btnStopVoice, 'click', stopSpeaking);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 194 | `  on(btnSpeak, 'click', () => {` | Defines an arrow function, often used as a short callback or reusable operation. |
| 195 | `    if (!synth) return bot('Spoken replies are not supported by this browser. Replies still appear as text.', { tone: 'warn', speak: false });` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 196 | `    prefs.speak = !prefs.speak; savePrefs(); btnSpeak.setAttribute('aria-pressed', String(prefs.speak));` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 197 | `    if (!prefs.speak) stopSpeaking();` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 198 | `    bot(prefs.speak ? 'Replies will be read aloud. Say or type "stop speaking" any time.' : 'Replies will no longer be read aloud.', { speak: false });` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 199 | `  });` | Closes the current function, object, array, callback, or expression. |
| 200 | `` | Blank line used to separate related code sections and improve readability. |
| 201 | `  /* ================================================================== voice input */` | Comment/documentation for developers; it does not run as application code. |
| 202 | `  const SR = window.SpeechRecognition \|\| window.webkitSpeechRecognition;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 203 | `  let rec = null, listening = false;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 204 | `  function setListening(v) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 205 | `    listening = v; listenBar.hidden = !v;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 206 | `    btnMic.setAttribute('aria-pressed', String(v)); btnMic.setAttribute('aria-label', v ? 'Stop voice input' : 'Start voice input'); btnMic.title = btnMic.getAttribute('aria-lab...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 207 | `  }` | Closes the current function, object, array, callback, or expression. |
| 208 | `  function stopListening() { if (rec) { try { rec.abort(); } catch (e) { /* ignore */ } rec = null; } if (listening) setListening(false); }` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 209 | `  function micHelp(kind) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 210 | `    const steps = ['Click the lock (or tune) icon left of the address bar, open Site settings, and set Microphone to Allow. Then reload the page.',` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 211 | `      'On a phone: open the browser\'s Settings > Site settings > Microphone, and allow this site. Also check the phone\'s own app permission for the browser.',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 212 | `      'The microphone only turns on after you press the mic button, and turns off when you press it again, say nothing, or close the assistant.'];` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 213 | `    bot(kind === 'denied' ? 'Microphone access is blocked.' : 'How to allow the microphone:', { tone: kind === 'denied' ? 'err' : undefined, steps, note: 'You can always type th...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 214 | `  }` | Closes the current function, object, array, callback, or expression. |
| 215 | `  function startVoice() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 216 | `    if (listening) { stopListening(); return; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 217 | `    if (!SR) { bot('Voice input is not supported by this browser. Chrome, Edge and Safari usually support it. Typing works for every command.', { tone: 'warn' }); return; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 218 | `    if (!window.isSecureContext) { bot('The microphone needs a secure page: open the site with https:// or http://localhost.', { tone: 'err' }); return; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 219 | `    let ok = false; try { ok = sessionStorage.getItem(VOICE_OK) === '1'; } catch (e) { /* ignore */ }` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 220 | `    if (!ok) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 221 | `      bot('Before using voice: this site does not record or store your voice. But your browser\'s speech recognition may send the audio to the browser vendor (for example Google...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 222 | `        tone: 'warn', speak: false, acts: [{ label: 'Continue with voice', fn: () => { try { sessionStorage.setItem(VOICE_OK, '1'); } catch (e) { /* ignore */ } Audit.log('voice...` | Reads or writes browser storage so local interface data can persist on this device. |
| 223 | `      });` | Closes the current function, object, array, callback, or expression. |
| 224 | `      return;` | Returns a result or changes the current program flow. |
| 225 | `    }` | Closes the current function, object, array, callback, or expression. |
| 226 | `    beginVoice();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 227 | `  }` | Closes the current function, object, array, callback, or expression. |
| 228 | `  function beginVoice() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 229 | `    stopSpeaking();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 230 | `    try {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 231 | `      rec = new SR(); rec.lang = prefs.lang; rec.interimResults = true; rec.continuous = false; rec.maxAlternatives = 1;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 232 | `    } catch (e) { bot('Could not start voice input in this browser.', { tone: 'err' }); return; }` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 233 | `    let finalText = '', gotAny = false;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 234 | `    rec.onstart = () => { setListening(true); Audit.log('voice_start', prefs.lang, 'ok'); };` | Defines an arrow function, often used as a short callback or reusable operation. |
| 235 | `    rec.onresult = ev => {` | Defines an arrow function, often used as a short callback or reusable operation. |
| 236 | `      let interim = '';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 237 | `      for (let i = ev.resultIndex; i < ev.results.length; i++) { const r = ev.results[i]; gotAny = true; if (r.isFinal) finalText += r[0].transcript; else interim += r[0].transc...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 238 | `      input.value = clean(finalText + interim, 300); autosize();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 239 | `    };` | Closes the current function, object, array, callback, or expression. |
| 240 | `    rec.onerror = ev => {` | Defines an arrow function, often used as a short callback or reusable operation. |
| 241 | `      const e = ev && ev.error; setListening(false);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 242 | `      if (e === 'not-allowed' \|\| e === 'service-not-allowed') { Audit.log('voice_error', 'permission', 'denied'); micHelp('denied'); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 243 | `      else if (e === 'no-speech') bot('I did not hear anything. Press the mic and try again, or type your request.', { tone: 'warn', speak: false });` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 244 | `      else if (e === 'audio-capture') bot('No microphone was found. Check that one is connected and not used by another app.', { tone: 'err', speak: false });` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 245 | `      else if (e === 'network') bot('Speech recognition needs a network connection in this browser and could not reach its service. Try typing instead.', { tone: 'err', speak: f...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 246 | `      else if (e === 'language-not-supported') bot('This browser does not support that voice language. Try the other language option or type.', { tone: 'err', speak: false });` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 247 | `      else if (e !== 'aborted') bot('Voice recognition stopped (' + safeTxt(e \|\| 'unknown error') + '). You can type instead.', { tone: 'err', speak: false });` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 248 | `    };` | Closes the current function, object, array, callback, or expression. |
| 249 | `    rec.onend = () => {` | Defines an arrow function, often used as a short callback or reusable operation. |
| 250 | `      const was = listening; setListening(false); rec = null;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 251 | `      const text = clean(finalText \|\| input.value, 300);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 252 | `      if (was && gotAny && text) { speakingVoiceInput = true; submit(text).finally(() => { speakingVoiceInput = false; }); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 253 | `    };` | Closes the current function, object, array, callback, or expression. |
| 254 | `    try { rec.start(); } catch (e) { setListening(false); bot('Could not start the microphone. Try again.', { tone: 'err' }); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 255 | `  }` | Closes the current function, object, array, callback, or expression. |
| 256 | `  on(btnMic, 'click', startVoice);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 257 | `  on(btnStopListen, 'click', stopListening);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 258 | `  on(langSel, 'change', () => { prefs.lang = langSel.value; savePrefs(); if (listening) stopListening(); });` | Defines an arrow function, often used as a short callback or reusable operation. |
| 259 | `` | Blank line used to separate related code sections and improve readability. |
| 260 | `  /* ================================================================== pending (cross-page) commands */` | Comment/documentation for developers; it does not run as application code. |
| 261 | `  const PENDING_OK = ['arrived', 'fill_search', 'focus_field', 'set_filter_date', 'set_filter_session', 'clear_filters', 'export_csv', 'open_help'];` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 262 | `  function setPending(o) { try { sessionStorage.setItem(PEND, JSON.stringify(Object.assign({ t: Date.now() }, o))); } catch (e) { /* ignore */ } }` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 263 | `  function takePending() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 264 | `    try { const v = sessionStorage.getItem(PEND); sessionStorage.removeItem(PEND); if (!v) return null; const o = JSON.parse(v); if (o && PENDING_OK.includes(o.a) && Date.now() ...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 265 | `    return null;` | Returns a result or changes the current program flow. |
| 266 | `  }` | Closes the current function, object, array, callback, or expression. |
| 267 | `  function go(page, pend) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 268 | `    if (!PAGE_FILES.includes(page)) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 269 | `    setPending(pend \|\| { a: 'arrived', p: page });` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 270 | `    setTimeout(() => { location.assign(page); }, reduceMotion() ? 0 : 350); // let the confirmation message render first` | Defines an arrow function, often used as a short callback or reusable operation. |
| 271 | `  }` | Closes the current function, object, array, callback, or expression. |
| 272 | `` | Blank line used to separate related code sections and improve readability. |
| 273 | `  /* ================================================================== ACTION ALLOWLIST (the only things the assistant can do) */` | Comment/documentation for developers; it does not run as application code. |
| 274 | `  const FOCUSABLE = { 'records.html': ['fsearch', 'fdate', 'fsession'], 'attendance.html': ['session'], 'register.html': ['name', 'roll', 'cls'] };` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 275 | `  const validDate = s => { if (!/^\d{4}-\d{2}-\d{2}$/.test(String(s))) return false; const d = new Date(s + 'T00:00:00'); return !isNaN(d) && d.toISOString().slice(0, 10) === s; };` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 276 | `  function leavingRisk() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 277 | `    if (here !== 'register.html') return '';` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 278 | `    const n = gid('count') ? Number(gid('count').textContent) : 0;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 279 | `    const typed = ['name', 'roll', 'cls'].some(i => gid(i) && gid(i).value.trim());` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 280 | `    return n > 0 \|\| typed ? 'You have unsaved registration details or face samples on this page. Leaving the page discards them.' : '';` | Returns a result or changes the current program flow. |
| 281 | `  }` | Closes the current function, object, array, callback, or expression. |
| 282 | `  let focusInPage = false; // set when an action moves focus to a page field, so the chat box does not steal it back` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 283 | `  const onPage = (p, what) => here === p ? null : { ok: false, msg: what + ' is only available on the ' + Core.PAGES[p].title + ' page.' };` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 284 | `` | Blank line used to separate related code sections and improve readability. |
| 285 | `  const ACTIONS = {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 286 | `    navigate: {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 287 | `      label: p => 'Open the ' + Core.PAGES[p.page].title + ' page',` | Defines an arrow function, often used as a short callback or reusable operation. |
| 288 | `      validate: p => p && PAGE_FILES.includes(p.page) ? { page: p.page } : null,` | Defines an arrow function, often used as a short callback or reusable operation. |
| 289 | `      risk: p => p.page !== here ? leavingRisk() : '',` | Defines an arrow function, often used as a short callback or reusable operation. |
| 290 | `      run(p) {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 291 | `        if (p.page === here) return { ok: true, msg: 'You are already on the ' + Core.PAGES[p.page].title + ' page.' };` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 292 | `        go(p.page); return { ok: true, msg: 'Opening the ' + Core.PAGES[p.page].title + ' page…' };` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 293 | `      }` | Closes the current function, object, array, callback, or expression. |
| 294 | `    },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 295 | `    fill_search: {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 296 | `      label: p => 'Type a search term into the Records search box',` | Defines an arrow function, often used as a short callback or reusable operation. |
| 297 | `      validate: p => { const v = clean(p && p.value, 60); return v ? { value: v } : null; },` | Defines an arrow function, often used as a short callback or reusable operation. |
| 298 | `      run(p) {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 299 | `        if (here !== 'records.html') { go('records.html', { a: 'fill_search', v: p.value }); return { ok: true, msg: 'Taking you to Records to search…' }; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 300 | `        const el = gid('fsearch'); if (!el) return { ok: false, msg: 'The search box was not found on this page.' };` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 301 | `        el.value = p.value; el.dispatchEvent(new Event('input', { bubbles: true })); el.focus(); focusInPage = true;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 302 | `        return { ok: true, msg: 'Searched the records for "' + p.value + '". Use Clear filters to reset.' };` | Returns a result or changes the current program flow. |
| 303 | `      }` | Closes the current function, object, array, callback, or expression. |
| 304 | `    },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 305 | `    focus_field: {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 306 | `      label: p => 'Move the cursor to a field',` | Defines an arrow function, often used as a short callback or reusable operation. |
| 307 | `      validate: p => p && FOCUSABLE[p.page] && FOCUSABLE[p.page].includes(p.id) ? { page: p.page, id: p.id } : null,` | Defines an arrow function, often used as a short callback or reusable operation. |
| 308 | `      run(p) {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 309 | `        if (here !== p.page) { go(p.page, { a: 'focus_field', page: p.page, id: p.id }); return { ok: true, msg: 'Taking you to the ' + Core.PAGES[p.page].title + ' page…' }; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 310 | `        const el = gid(p.id); if (!el) return { ok: false, msg: 'That field was not found on this page.' };` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 311 | `        el.scrollIntoView({ block: 'center', behavior: reduceMotion() ? 'auto' : 'smooth' }); el.focus(); focusInPage = true;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 312 | `        const lab = document.querySelector('label[for="' + p.id + '"]');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 313 | `        return { ok: true, msg: 'The "' + (lab ? lab.textContent.trim() : p.id) + '" field is ready.' + (p.id === 'fsearch' ? ' It filters records by name or roll number as you ...` | Returns a result or changes the current program flow. |
| 314 | `      }` | Closes the current function, object, array, callback, or expression. |
| 315 | `    },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 316 | `    set_filter_date: {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 317 | `      label: p => 'Filter records by date ' + p.date,` | Defines an arrow function, often used as a short callback or reusable operation. |
| 318 | `      validate: p => p && validDate(p.date) ? { date: p.date } : null,` | Defines an arrow function, often used as a short callback or reusable operation. |
| 319 | `      run(p) {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 320 | `        if (here !== 'records.html') { go('records.html', { a: 'set_filter_date', date: p.date }); return { ok: true, msg: 'Taking you to Records…' }; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 321 | `        const el = gid('fdate'); if (!el) return { ok: false, msg: 'The date filter was not found.' };` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 322 | `        el.value = p.date; el.dispatchEvent(new Event('input', { bubbles: true }));` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 323 | `        return { ok: true, msg: 'Showing records for ' + p.date + '.' };` | Returns a result or changes the current program flow. |
| 324 | `      }` | Closes the current function, object, array, callback, or expression. |
| 325 | `    },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 326 | `    set_filter_session: {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 327 | `      label: p => 'Filter records by session',` | Defines an arrow function, often used as a short callback or reusable operation. |
| 328 | `      validate: p => { const v = clean(p && p.session, 40); return v ? { session: v } : null; },` | Defines an arrow function, often used as a short callback or reusable operation. |
| 329 | `      run(p) {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 330 | `        if (here !== 'records.html') { go('records.html', { a: 'set_filter_session', session: p.session }); return { ok: true, msg: 'Taking you to Records…' }; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 331 | `        const sel = gid('fsession'); if (!sel) return { ok: false, msg: 'The session filter was not found.' };` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 332 | `        const opt = [...sel.options].find(o => o.value && o.value.toLowerCase() === p.session.toLowerCase());` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 333 | `        if (!opt) return { ok: false, msg: 'No session called "' + p.session + '" exists in the records yet. Available: ' + ([...sel.options].map(o => o.value).filter(Boolean).j...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 334 | `        sel.value = opt.value; sel.dispatchEvent(new Event('input', { bubbles: true }));` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 335 | `        return { ok: true, msg: 'Showing records for session "' + opt.value + '".' };` | Returns a result or changes the current program flow. |
| 336 | `      }` | Closes the current function, object, array, callback, or expression. |
| 337 | `    },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 338 | `    clear_filters: {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 339 | `      label: () => 'Clear the Records filters',` | Defines an arrow function, often used as a short callback or reusable operation. |
| 340 | `      validate: () => ({}),` | Defines an arrow function, often used as a short callback or reusable operation. |
| 341 | `      run() {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 342 | `        if (here !== 'records.html') { go('records.html', { a: 'clear_filters' }); return { ok: true, msg: 'Taking you to Records…' }; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 343 | `        const b = gid('fclear'); if (!b) return { ok: false, msg: 'The Clear filters button was not found.' };` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 344 | `        b.click(); return { ok: true, msg: 'Filters cleared.' };` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 345 | `      }` | Closes the current function, object, array, callback, or expression. |
| 346 | `    },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 347 | `    export_csv: {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 348 | `      label: () => 'Download the currently filtered attendance records as a CSV file',` | Defines an arrow function, often used as a short callback or reusable operation. |
| 349 | `      validate: () => ({}),` | Defines an arrow function, often used as a short callback or reusable operation. |
| 350 | `      risk: () => 'The file contains names, roll numbers, classes and attendance times (personal data). Store and share it carefully.',` | Defines an arrow function, often used as a short callback or reusable operation. |
| 351 | `      run() {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 352 | `        if (here !== 'records.html') { go('records.html', { a: 'export_csv' }); return { ok: true, msg: 'Taking you to Records first…' }; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 353 | `        const b = gid('csv'); if (!b) return { ok: false, msg: 'The Download CSV button was not found.' };` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 354 | `        b.click(); return { ok: true, msg: 'CSV download started (the browser may ask where to save it).' };` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 355 | `      }` | Closes the current function, object, array, callback, or expression. |
| 356 | `    },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 357 | `    open_help: {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 358 | `      label: () => 'Open a troubleshooting answer on the Contact page',` | Defines an arrow function, often used as a short callback or reusable operation. |
| 359 | `      validate: p => p && Number.isInteger(p.index) && p.index >= 0 && p.index < Core.HELP_ITEMS.length ? { index: p.index } : null,` | Defines an arrow function, often used as a short callback or reusable operation. |
| 360 | `      run(p) {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 361 | `        if (here !== 'contact.html') { go('contact.html', { a: 'open_help', index: p.index }); return { ok: true, msg: 'Opening the Contact page…' }; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 362 | `        const d = document.querySelectorAll('details')[p.index]; if (!d) return { ok: false, msg: 'That help section was not found.' };` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 363 | `        d.open = true; d.scrollIntoView({ block: 'center', behavior: reduceMotion() ? 'auto' : 'smooth' }); const s = d.querySelector('summary'); if (s) { s.focus(); focusInPage...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 364 | `        return { ok: true, msg: 'Opened: ' + Core.HELP_ITEMS[p.index].q };` | Returns a result or changes the current program flow. |
| 365 | `      }` | Closes the current function, object, array, callback, or expression. |
| 366 | `    },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 367 | `    set_theme: {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 368 | `      label: p => 'Change the colour ' + (p.mode ? 'mode to ' + p.mode : 'scheme to ' + p.preset),` | Defines an arrow function, often used as a short callback or reusable operation. |
| 369 | `      validate: p => { if (!p) return null; if (['auto', 'light', 'dark'].includes(p.mode)) return { mode: p.mode }; if (window.Theme && p.preset && Theme.PRESETS[p.preset]) ret...` | Reads or updates the browser page, its elements, or browser-provided information. |
| 370 | `      run(p) { if (!window.Theme) return { ok: false, msg: 'The theme system is not available on this page.' }; Theme.set(p.mode ? { mode: p.mode } : { preset: p.preset }); retu...` | Reads or updates the browser page, its elements, or browser-provided information. |
| 371 | `    },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 372 | `    reset_theme: {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 373 | `      label: () => 'Reset ALL colour settings (mode, scheme and custom colours) to the defaults',` | Defines an arrow function, often used as a short callback or reusable operation. |
| 374 | `      validate: () => ({}), risk: () => 'Your custom colours will be lost.',` | Defines an arrow function, often used as a short callback or reusable operation. |
| 375 | `      run() { if (!window.Theme) return { ok: false, msg: 'The theme system is not available.' }; Theme.reset(); return { ok: true, msg: 'Colours reset to the defaults.' }; }` | Reads or updates the browser page, its elements, or browser-provided information. |
| 376 | `    },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 377 | `    show_security: { label: () => 'Show the security status', validate: () => ({}), run() { setState('open'); setView('sec'); return { ok: true, msg: 'Security status is shown i...` | Defines an arrow function, often used as a short callback or reusable operation. |
| 378 | `    stop_speaking: { label: () => 'Stop speaking', validate: () => ({}), run() { stopSpeaking(); stopListening(); return { ok: true, msg: 'Stopped.' }; } },` | Defines an arrow function, often used as a short callback or reusable operation. |
| 379 | `    close_assistant: { label: () => 'Close the assistant', validate: () => ({}), run() { setTimeout(() => setState('closed'), 50); return { ok: true, msg: 'Closing. Press the Fa...` | Defines an arrow function, often used as a short callback or reusable operation. |
| 380 | `    minimize_assistant: { label: () => 'Minimize', validate: () => ({}), run() { setState('min'); return { ok: true, msg: 'Minimized. Press the restore button in the header to c...` | Defines an arrow function, often used as a short callback or reusable operation. |
| 381 | `    maximize_assistant: { label: () => 'Maximize', validate: () => ({}), run() { setState('max'); return { ok: true, msg: 'Maximized.' }; } },` | Defines an arrow function, often used as a short callback or reusable operation. |
| 382 | `    clear_chat: { label: () => 'Clear chat', validate: () => ({}), run() { clearChat(); return { ok: true, msg: null }; } }` | Defines an arrow function, often used as a short callback or reusable operation. |
| 383 | `  };` | Closes the current function, object, array, callback, or expression. |
| 384 | `` | Blank line used to separate related code sections and improve readability. |
| 385 | `  /* client-side throttle: stops runaway command loops (a UX safeguard, not server rate limiting) */` | Comment/documentation for developers; it does not run as application code. |
| 386 | `  const stamps = [];` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 387 | `  function throttled() { const now = Date.now(); while (stamps.length && now - stamps[0] > 30000) stamps.shift(); if (stamps.length >= 25) return true; stamps.push(now); return ...` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 388 | `` | Blank line used to separate related code sections and improve readability. |
| 389 | `  let pending = null; // consequential action waiting for the person's confirmation` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 390 | `  function run(name, params, opts) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 391 | `    opts = opts \|\| {};` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 392 | `    const def = Object.prototype.hasOwnProperty.call(ACTIONS, name) ? ACTIONS[name] : null;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 393 | `    if (!def) { Audit.log('action_blocked', name, 'not_in_allowlist'); bot('I can only perform a fixed list of safe actions, and that one is not on it.', { tone: 'err' }); retur...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 394 | `    const p = def.validate(params \|\| {});` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 395 | `    if (!p) { Audit.log('action_rejected', name, 'invalid_params'); bot('That request had invalid details, so I did not do it.', { tone: 'err' }); return; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 396 | `    if (throttled()) { Audit.log('action_throttled', name, 'rate_limited'); bot('That is a lot of commands in a short time. Please wait a few seconds and try again.', { tone: 'w...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 397 | `    const risk = def.risk ? def.risk(p) : '';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 398 | `    if (risk && !opts.confirmed) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 399 | `      pending = { name, p, at: Date.now() };` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 400 | `      Audit.log('confirm_requested', name, 'waiting');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 401 | `      bot('I am about to: ' + def.label(p) + '.', {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 402 | `        tone: 'warn', note: risk + ' Nothing happens until you confirm.',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 403 | `        acts: [{ label: 'Confirm', fn: b => confirmPending(b) }, { label: 'Cancel', cls: 'danger', fn: () => cancelPending() }]` | Defines an arrow function, often used as a short callback or reusable operation. |
| 404 | `      });` | Closes the current function, object, array, callback, or expression. |
| 405 | `      return;` | Returns a result or changes the current program flow. |
| 406 | `    }` | Closes the current function, object, array, callback, or expression. |
| 407 | `    let r; try { r = def.run(p); } catch (e) { r = { ok: false, msg: 'Something went wrong while doing that. Nothing was changed.' }; }` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 408 | `    Audit.log(name, name === 'fill_search' ? 'search_term_len_' + (p.value \|\| '').length : (p.page \|\| p.mode \|\| p.preset \|\| p.date \|\| ''), r.ok ? 'ok' : 'failed');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 409 | `    if (r.msg) bot(r.msg, { tone: r.ok ? (r.quiet ? undefined : 'ok') : 'warn' });` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 410 | `  }` | Closes the current function, object, array, callback, or expression. |
| 411 | `  function confirmPending() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 412 | `    if (!pending) return bot('There is nothing waiting for confirmation.', { speak: false });` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 413 | `    if (Date.now() - pending.at > 60000) { pending = null; return bot('That confirmation expired. Please ask again.', { tone: 'warn' }); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 414 | `    const { name, p } = pending; pending = null; Audit.log('confirmed', name, 'ok'); run(name, p, { confirmed: true });` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 415 | `  }` | Closes the current function, object, array, callback, or expression. |
| 416 | `  function cancelPending() { if (pending) { Audit.log('cancelled', pending.name, 'ok'); pending = null; } bot('Cancelled. Nothing was changed.', { speak: false }); }` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 417 | `` | Blank line used to separate related code sections and improve readability. |
| 418 | `  function clearChat() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 419 | `    history.splice(0).forEach(el => el.remove()); root.classList.remove('fvai-talking'); pending = null; stopSpeaking(); lastBotText = '';` | Defines an arrow function, often used as a short callback or reusable operation. |
| 420 | `    Audit.log('clear_chat', 'local', 'ok');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 421 | `    welcome(true);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 422 | `  }` | Closes the current function, object, array, callback, or expression. |
| 423 | `  on(btnClear, 'click', clearChat);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 424 | `` | Blank line used to separate related code sections and improve readability. |
| 425 | `  /* ================================================================== page inspection (reads real DOM, never values) */` | Comment/documentation for developers; it does not run as application code. |
| 426 | `  function inspectPage() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 427 | `    const main = document.querySelector('main') \|\| document.body;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 428 | `    const text = el => (el.textContent \|\| '').replace(/\s+/g, ' ').trim();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 429 | `    const heads = [...main.querySelectorAll('h1,h2,h3')].map(text).filter(Boolean).slice(0, 12);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 430 | `    const fields = [...main.querySelectorAll('input,select,textarea')].filter(el => el.type !== 'hidden').map(el => {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 431 | `      const lab = el.id ? main.querySelector('label[for="' + el.id + '"]') : null;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 432 | `      return { id: el.id, type: el.type \|\| el.tagName.toLowerCase(), label: lab ? text(lab).replace(/:.*$/, '') : (el.getAttribute('aria-label') \|\| ''), required: el.require...` | Returns a result or changes the current program flow. |
| 433 | `    }).filter(f => f.label);` | Defines an arrow function, often used as a short callback or reusable operation. |
| 434 | `    const buttons = [...main.querySelectorAll('button')].filter(b => !b.closest('[hidden]')).map(text).filter(Boolean).slice(0, 14);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 435 | `    return { heads, fields, buttons, lead: (main.querySelector('.lead') ? text(main.querySelector('.lead')) : '') };` | Returns a result or changes the current program flow. |
| 436 | `  }` | Closes the current function, object, array, callback, or expression. |
| 437 | `  function dynamicDocs() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 438 | `    const info = inspectPage(), docs = [];` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 439 | `    info.heads.slice(0, 10).forEach(t => docs.push({ page: here, title: t, desc: 'A section on the ' + Core.PAGES[here].title + ' page.' }));` | Defines an arrow function, often used as a short callback or reusable operation. |
| 440 | `    info.fields.slice(0, 12).forEach(f => docs.push({ page: here, title: f.label, desc: 'A field on the ' + Core.PAGES[here].title + ' page.' }));` | Defines an arrow function, often used as a short callback or reusable operation. |
| 441 | `    info.buttons.slice(0, 10).forEach(t => docs.push({ page: here, title: t, desc: 'A button on the ' + Core.PAGES[here].title + ' page.' }));` | Defines an arrow function, often used as a short callback or reusable operation. |
| 442 | `    return docs;` | Returns a result or changes the current program flow. |
| 443 | `  }` | Closes the current function, object, array, callback, or expression. |
| 444 | `  let index = null;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 445 | `  const getIndex = () => index \|\| (index = Core.buildIndex(dynamicDocs()));` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 446 | `` | Blank line used to separate related code sections and improve readability. |
| 447 | `  const PAGE_TOPICS = { 'index.html': ['register', 'attendance', 'records'], 'about.html': ['recognition', 'privacy'], 'register.html': ['register'], 'attendance.html': ['attend...` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 448 | `  function explainPage(scope) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 449 | `    const pg = Core.PAGES[here] \|\| { title: document.title, desc: '' }, info = inspectPage();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 450 | `    const lines = [];` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 451 | `    if (scope === 'form') {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 452 | `      if (!info.fields.length) return bot('I do not see any form fields on the ' + pg.title + ' page. Try "explain the current page" instead.', { tone: 'warn' });` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 453 | `      bot('Here are the fields on the ' + pg.title + ' page:', {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 454 | `        steps: info.fields.map(f => f.label + (f.secret ? ' (password: I never read or store it)' : '') + ' — ' + (f.required ? 'required' : 'optional') + (f.max ? ', up to ' + ...` | Defines an arrow function, often used as a short callback or reusable operation. |
| 455 | `        note: 'I do not fill in or submit forms with personal details. ' + (PAGE_TOPICS[here].length ? 'Ask me "how do I ' + (here === 'register.html' ? 'register a student' : '...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 456 | `        acts: PAGE_TOPICS[here].slice(0, 2).map(id => { const t = Core.TOPICS.find(x => x.id === id); return { label: t.title, fn: () => showTopic(id) }; })` | Defines an arrow function, often used as a short callback or reusable operation. |
| 457 | `      });` | Closes the current function, object, array, callback, or expression. |
| 458 | `      return;` | Returns a result or changes the current program flow. |
| 459 | `    }` | Closes the current function, object, array, callback, or expression. |
| 460 | `    lines.push(pg.title + ' page: ' + pg.desc);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 461 | `    const steps = [];` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 462 | `    if (info.fields.length) steps.push('Fields: ' + info.fields.slice(0, 8).map(f => f.label).join(', ') + '.');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 463 | `    if (info.buttons.length) steps.push('Buttons: ' + info.buttons.slice(0, 8).join(', ') + '.');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 464 | `    if (info.heads.length > 1) steps.push('Sections: ' + info.heads.slice(1, 7).join(' · ') + '.');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 465 | `    bot(lines.join(' '), {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 466 | `      steps: steps.length ? steps : null, note: 'This comes from the real page content, not a guess.',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 467 | `      acts: PAGE_TOPICS[here].map(id => { const t = Core.TOPICS.find(x => x.id === id); return { label: t.title, fn: () => showTopic(id) }; })` | Defines an arrow function, often used as a short callback or reusable operation. |
| 468 | `    });` | Closes the current function, object, array, callback, or expression. |
| 469 | `  }` | Closes the current function, object, array, callback, or expression. |
| 470 | `` | Blank line used to separate related code sections and improve readability. |
| 471 | `  /* ================================================================== topics / overview / search results */` | Comment/documentation for developers; it does not run as application code. |
| 472 | `  function localTodayCount() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 473 | `    try { const logs = DB.logs().filter(l => l.date === DB.today()); return new Set(logs.map(l => l.id)).size + ' of ' + DB.people().length + ' registered people'; } catch (e) {...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 474 | `  }` | Closes the current function, object, array, callback, or expression. |
| 475 | `  function showTopic(id) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 476 | `    const t = Core.TOPICS.find(x => x.id === id); if (!t) return;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 477 | `    let note = t.note;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 478 | `    if (id === 'today') { const c = localTodayCount(); if (c) note = 'Right now this browser shows ' + c + ' marked present today (counted locally; nothing is sent anywhere).'; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 479 | `    const acts = [];` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 480 | `    if (t.page && t.page !== here) acts.push(openBtn(t.page));` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 481 | `    if (id === 'records' && here !== 'records.html') acts.push({ label: 'Focus the search box', fn: () => run('focus_field', { page: 'records.html', id: 'fsearch' }) });` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 482 | `    if (id === 'today') acts.push({ label: 'Show today in Records', fn: () => run('set_filter_date', { date: DB.today() }) });` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 483 | `    bot(t.title + ':', { steps: t.steps, note, acts });` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 484 | `  }` | Closes the current function, object, array, callback, or expression. |
| 485 | `  function overview() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 486 | `    bot('I am ' + NAME + ', a local assistant built from this site\'s own pages. FaceVector Attendance lets you register faces, take attendance by camera, review records, explor...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 487 | `      acts: PAGE_FILES.map(p => ({ label: Core.PAGES[p].title, fn: () => run('navigate', { page: p }) })),` | Defines an arrow function, often used as a short callback or reusable operation. |
| 488 | `      steps: ['Say or type: "Open Records", "How do I register a student?", "Search for a student named …", "Explain this page", "Dark mode", "Download CSV" (asks first), "Secur...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 489 | `        'Toggle Search website to search page content instead of asking me.',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 490 | `        'I never register people, change attendance, delete data, log in or change settings for you. I take you to the right place and you press the buttons.'],` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 491 | `      note: 'No external AI service is connected, so answers come from this project\'s own documentation and pages. Nothing you type leaves your browser.'` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 492 | `    });` | Closes the current function, object, array, callback, or expression. |
| 493 | `  }` | Closes the current function, object, array, callback, or expression. |
| 494 | `  function resultCard(r) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 495 | `    const d = r.doc, label = { page: 'Page', guide: 'How-to', help: 'Troubleshooting', content: 'On a page' }[d.kind] \|\| 'Result';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 496 | `    const b = h('button', { type: 'button', class: 'fvai-res' }, h('em', { text: label + ' · ' + Core.PAGES[d.page].title }), h('b', { text: d.title }), h('span', { text: String...` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 497 | `    b.addEventListener('click', () => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 498 | `      if (d.kind === 'guide') showTopic(d.topic);` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 499 | `      else if (d.kind === 'help') { bot(Core.HELP_ITEMS[d.help].q, { note: Core.HELP_ITEMS[d.help].a, acts: [{ label: 'Show on Contact page', fn: () => run('open_help', { index:...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 500 | `      else run('navigate', { page: d.page });` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 501 | `    });` | Closes the current function, object, array, callback, or expression. |
| 502 | `    return b;` | Returns a result or changes the current program flow. |
| 503 | `  }` | Closes the current function, object, array, callback, or expression. |
| 504 | `  function doSearch(q, fallback) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 505 | `    const res = Core.search(q, getIndex(), 6);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 506 | `    if (!res.length) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 507 | `      bot('I could not find "' + clean(q, 60) + '" in this website\'s pages or help text' + (fallback ? ', and I do not have an answer for it' : '') + '. I will not guess. Try o...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 508 | `        tone: 'warn', acts: PAGE_FILES.slice(0, 8).map(p => ({ label: Core.PAGES[p].title, fn: () => run('navigate', { page: p }) })),` | Defines an arrow function, often used as a short callback or reusable operation. |
| 509 | `        note: 'No external AI is connected, so I only know what this project contains.'` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 510 | `      });` | Closes the current function, object, array, callback, or expression. |
| 511 | `      return;` | Returns a result or changes the current program flow. |
| 512 | `    }` | Closes the current function, object, array, callback, or expression. |
| 513 | `    bot('Website search results for "' + clean(q, 60) + '":', { results: res.map(resultCard), speak: false });` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 514 | `    if (prefs.speak \|\| speakingVoiceInput) maybeSpeak('I found ' + res.length + ' results. The best match is ' + res[0].doc.title + '.');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 515 | `  }` | Closes the current function, object, array, callback, or expression. |
| 516 | `` | Blank line used to separate related code sections and improve readability. |
| 517 | `  /* ================================================================== main submit */` | Comment/documentation for developers; it does not run as application code. |
| 518 | `  let searchMode = false, busy = false;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 519 | `  function setSearchMode(v) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 520 | `    searchMode = v; btnSearch.setAttribute('aria-pressed', String(v)); modeBadge.textContent = v ? 'Website search' : 'Ask / command';` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 521 | `    input.placeholder = v ? 'Search pages, buttons, help…' : 'Ask or give a command…';` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 522 | `  }` | Closes the current function, object, array, callback, or expression. |
| 523 | `  on(btnSearch, 'click', () => { setSearchMode(!searchMode); input.focus(); bot(searchMode ? 'Website search is on: whatever you type searches the pages, buttons and help text. ...` | Defines an arrow function, often used as a short callback or reusable operation. |
| 524 | `` | Blank line used to separate related code sections and improve readability. |
| 525 | `  async function submit(text) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 526 | `    text = clean(text, 300); if (!text \|\| busy) return;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 527 | `    busy = true; btnSend.disabled = true; focusInPage = false;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 528 | `    try {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 529 | `      userMsg(text); input.value = ''; autosize();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 530 | `      await thinking();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 531 | `      if (pending && Date.now() - pending.at > 60000) pending = null;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 532 | `      const r = Core.parse(text, { pendingConfirm: !!pending, searchMode, now: new Date() });` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 533 | `      if (pending && r.intent !== 'confirm' && r.intent !== 'cancel') { Audit.log('cancelled', pending.name, 'superseded'); pending = null; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 534 | `      switch (r.intent) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 535 | `        case 'confirm': confirmPending(); break;` | Selects the matching branch of a switch statement. |
| 536 | `        case 'cancel': cancelPending(); break;` | Selects the matching branch of a switch statement. |
| 537 | `        case 'action':` | Selects the matching branch of a switch statement. |
| 538 | `          if (r.name === 'navigate' && r.via === 'settings') bot('There is no page named "Settings". The recognition settings (threshold and margin) live inside the Admin page, ...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 539 | `          run(r.name, r.params); break;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 540 | `        case 'overview': overview(); break;` | Selects the matching branch of a switch statement. |
| 541 | `        case 'explain_page': explainPage(r.scope); break;` | Selects the matching branch of a switch statement. |
| 542 | `        case 'topic': showTopic(r.topic); break;` | Selects the matching branch of a switch statement. |
| 543 | `        case 'help_item': { const it = Core.HELP_ITEMS[r.index]; bot(it.q, { note: it.a, acts: [{ label: 'Show on Contact page', fn: () => run('open_help', { index: r.index }) }...` | Defines an arrow function, often used as a short callback or reusable operation. |
| 544 | `        case 'choose': bot('Which page do you mean?', { acts: r.pages.map(p => ({ label: Core.PAGES[p].title, fn: () => run('navigate', { page: p }) })) }); break;` | Defines an arrow function, often used as a short callback or reusable operation. |
| 545 | `        case 'refuse': Audit.log('refused', r.reason, 'blocked'); bot(r.msg, { tone: 'warn', acts: r.page ? [openBtn(r.page)] : [] }); break;` | Selects the matching branch of a switch statement. |
| 546 | `        case 'absent': bot(r.msg, { tone: 'warn' }); break;` | Selects the matching branch of a switch statement. |
| 547 | `        case 'search': doSearch(r.query, r.fallback); break;` | Selects the matching branch of a switch statement. |
| 548 | `        default: break;` | Selects the matching branch of a switch statement. |
| 549 | `      }` | Closes the current function, object, array, callback, or expression. |
| 550 | `    } catch (e) {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 551 | `      bot('Sorry, something went wrong and nothing was changed. You can try again or rephrase.', { tone: 'err' });` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 552 | `    } finally { busy = false; btnSend.disabled = false; if (view === 'chat' && state !== 'closed' && !focusInPage) input.focus(); }` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 553 | `  }` | Closes the current function, object, array, callback, or expression. |
| 554 | `` | Blank line used to separate related code sections and improve readability. |
| 555 | `  function autosize() { input.rows = 1; input.style.height = 'auto'; input.style.height = Math.min(input.scrollHeight, 110) + 'px'; }` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 556 | `  on(input, 'input', autosize);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 557 | `  on(input, 'keydown', e => { if (e.key === 'Enter' && !e.shiftKey && !e.isComposing) { e.preventDefault(); submit(input.value); } });` | Defines an arrow function, often used as a short callback or reusable operation. |
| 558 | `  on(btnSend, 'click', () => submit(input.value));` | Defines an arrow function, often used as a short callback or reusable operation. |
| 559 | `  on(chips, 'click', e => { const c = e.target.closest('.fvai-chip'); if (c) submit(c.textContent); });` | Defines an arrow function, often used as a short callback or reusable operation. |
| 560 | `` | Blank line used to separate related code sections and improve readability. |
| 561 | `  /* ================================================================== security status panel */` | Comment/documentation for developers; it does not run as application code. |
| 562 | `  const SEV = { critical: 5, high: 4, medium: 3, low: 2, info: 1 };` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 563 | `  function collectIssues() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 564 | `    const now = Date.now(), out = [], ev = Audit.list(), day = ev.filter(e => now - e.t < 864e5);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 565 | `    const add = (sev, kind, title, detail, fix, t) => out.push({ sev, kind, title, detail, fix, t: t \|\| now });` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 566 | `    const last = type => { const a = ev.filter(e => e.type === type); return a.length ? a[a.length - 1].t : 0; };` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 567 | `    const hasStore = typeof store !== 'undefined' && typeof DB !== 'undefined';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 568 | `    try {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 569 | `      if (hasStore && !store.get('auth', null)) add('high', 'confirmed', 'Admin password is not set', 'Until a password exists, anyone using this browser can create it and then ...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 570 | `      const lock = hasStore ? store.get('authlock', { fails: 0, until: 0 }) : { fails: 0, until: 0 };` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 571 | `      if (lock && lock.until > now) add('high', 'confirmed', 'Admin login is locked after repeated wrong passwords', 'The lock ends at ' + new Date(lock.until).toLocaleTimeStrin...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 572 | `      else if (lock && lock.fails > 0) add('medium', 'confirmed', lock.fails + ' recent wrong admin password attempt(s)', 'The counter resets after a correct login or a lock-out...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 573 | `    } catch (e) { /* ignore */ }` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 574 | `    const failed = day.filter(e => e.type === 'login_failed').length, locks = ev.filter(e => e.type === 'login_lockout').length;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 575 | `    if (failed >= 3) add('medium', 'confirmed', failed + ' failed admin logins in the last 24 hours', 'Logged by this browser since the monitoring hooks were installed.', 'Revie...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 576 | `    if (locks) add('high', 'confirmed', 'Admin lock-out triggered ' + locks + ' time(s) in the audit log', 'Five wrong passwords in a row locks the login for 5 minutes.', 'Inves...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 577 | `    const denied = ev.filter(e => e.type === 'admin_action_denied').length;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 578 | `    if (denied) add('medium', 'confirmed', denied + ' admin action(s) attempted without a valid admin session', 'The Admin page refused them and asked for a login.', 'Usually a ...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 579 | `    const resets = ev.filter(e => e.type === 'data_reset').length;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 580 | `    if (resets) add('high', 'confirmed', 'Local data was reset via "Forgot password" ' + resets + ' time(s)', 'That action deletes all students, face vectors and records on this...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 581 | `    const blocked = ev.filter(e => e.type === 'action_blocked' \|\| e.type === 'refused').length;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 582 | `    if (blocked) add('info', 'confirmed', 'The assistant refused ' + blocked + ' request(s)', 'Examples: deleting data, bypassing login, or actions outside its allowlist.', 'No ...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 583 | `    const host = location.hostname, local = ['localhost', '127.0.0.1', '[::1]', '::1'].includes(host);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 584 | `    if (location.protocol === 'file:') add('high', 'confirmed', 'Opened from a file, not a web server', 'Camera and secure crypto (needed for the Admin password) do not work fro...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 585 | `    else if (location.protocol === 'http:' && !local) add('high', 'confirmed', 'Page is served over HTTP, not HTTPS', 'Traffic can be read or changed in transit, and the camera/...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 586 | `    const csp = document.querySelector('meta[http-equiv="Content-Security-Policy"]');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 587 | `    if (!csp) add('medium', 'confirmed', 'This page has no Content-Security-Policy', 'A CSP limits what scripts can run if an XSS bug appears.', 'Add the same CSP meta tag the o...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 588 | `    else if (/unsafe-eval\|unsafe-inline/.test(csp.content)) add('medium', 'confirmed', 'CSP allows unsafe-inline or unsafe-eval', csp.content.slice(0, 120), 'Remove those keywo...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 589 | `    const ext = [...document.scripts].filter(s => s.src && new URL(s.src, location.href).origin !== location.origin);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 590 | `    ext.forEach(s => { if (!s.integrity) add('medium', 'potential', 'Third-party script without Subresource Integrity', new URL(s.src).host + new URL(s.src).pathname.replace(/(....` | Defines an arrow function, often used as a short callback or reusable operation. |
| 591 | `    if ([...document.querySelectorAll('link[rel=stylesheet]')].some(l => new URL(l.href, location.href).origin !== location.origin)) add('low', 'potential', 'External stylesheet...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 592 | `    try {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 593 | `      if (hasStore) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 594 | `        const rp = store.get('people', []), rl = store.get('logs', []);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 595 | `        const badP = (Array.isArray(rp) ? rp.length : (rp && Object.keys(rp).length ? 1 : 0)) - DB.people().length, badL = (Array.isArray(rl) ? rl.length : (rl && Object.keys(rl...` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 596 | `        if (badP > 0 \|\| badL > 0) add('medium', 'potential', 'Stored records failed validation', (badP > 0 ? badP + ' student record(s) ' : '') + (badL > 0 ? badL + ' attendan...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 597 | `        const n = DB.people().length;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 598 | `        if (n) add('medium', 'potential', n + ' face-vector profile(s) stored unencrypted in this browser', 'localStorage is readable by anyone with access to this browser profi...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 599 | `      }` | Closes the current function, object, array, callback, or expression. |
| 600 | `    } catch (e) { /* ignore */ }` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 601 | `    if (SR) add('info', 'potential', 'Voice input may send audio to the browser vendor', 'This site never records or stores audio, but the browser\'s speech recognition can use ...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 602 | `    add('info', 'confirmed', 'Not covered by this panel', 'This local browser panel cannot inspect server logs, API traffic, database access, server file changes, or other apps....` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 603 | `    return out.sort((a, b) => SEV[b.sev] - SEV[a.sev]);` | Returns a result or changes the current program flow. |
| 604 | `  }` | Closes the current function, object, array, callback, or expression. |
| 605 | `  const fmt = t => new Date(t).toLocaleString();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 606 | `  function reportText(issues, ev) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 607 | `    return ['FaceVector security status (' + fmt(Date.now()) + ')', 'Scope: this browser only. Not a guarantee of security.', ''].concat(` | Returns a result or changes the current program flow. |
| 608 | `      issues.map(i => '[' + i.sev.toUpperCase() + '/' + i.kind + '] ' + i.title + ' - ' + i.detail + ' Fix: ' + i.fix),` | Defines an arrow function, often used as a short callback or reusable operation. |
| 609 | `      ['', 'Audit events (latest 25, newest first):'], ev.slice(-25).reverse().map(e => fmt(e.t) + ' ' + e.type + ' ' + e.detail + ' ' + e.outcome)).join('\n');` | Defines an arrow function, often used as a short callback or reusable operation. |
| 610 | `  }` | Closes the current function, object, array, callback, or expression. |
| 611 | `  function renderSecurity() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 612 | `    secBox.textContent = '';` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 613 | `    if (!isAdminSession()) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 614 | `      Audit.log('security_view', 'panel', 'denied_not_admin');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 615 | `      secBox.append(h('p', { text: 'Security reports are limited to a logged-in admin. Log in on the Admin page, then come back to this tab.' }),` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 616 | `        h('p', { class: 'fvai-note', text: 'This browser-only password protects local Admin data and settings. Server dashboards use separate authenticated Admin accounts and se...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 617 | `        h('div', { class: 'fvai-acts' }, btn('Open Admin', () => run('navigate', { page: 'admin.html' }))));` | Defines an arrow function, often used as a short callback or reusable operation. |
| 618 | `      return;` | Returns a result or changes the current program flow. |
| 619 | `    }` | Closes the current function, object, array, callback, or expression. |
| 620 | `    Audit.log('security_view', 'panel', 'ok');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 621 | `    const issues = collectIssues(), ev = Audit.list();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 622 | `    secBox.append(` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 623 | `      h('div', { class: 'fvai-issue info' }, h('div', { class: 'fvai-ih' }, h('span', { class: 'badge ok', text: 'Active' }), 'Monitoring status'),` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 624 | `        h('p', { text: 'Client-side checks ran at ' + new Date().toLocaleTimeString() + ' for this browser and this page. Events are recorded while pages are open. This is not r...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 625 | `      h('h3', { text: 'Findings (' + issues.length + ')' }));` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 626 | `    issues.forEach(i => {` | Defines an arrow function, often used as a short callback or reusable operation. |
| 627 | `      const sevCls = i.sev === 'critical' \|\| i.sev === 'high' ? 'bad' : i.sev === 'medium' ? 'warn' : '';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 628 | `      secBox.append(h('div', { class: 'fvai-issue ' + i.sev }, h('div', { class: 'fvai-ih' }, h('span', { class: 'badge ' + sevCls, text: i.sev }), h('span', { class: 'badge', t...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 629 | `        h('p', { text: i.detail }), h('span', { class: 'fix', text: 'Recommended: ' + i.fix })));` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 630 | `    });` | Closes the current function, object, array, callback, or expression. |
| 631 | `    secBox.append(h('h3', { text: 'Audit events (latest 25, no message content stored)' }));` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 632 | `    const recent = ev.slice(-25).reverse();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 633 | `    if (!recent.length) secBox.append(h('p', { text: 'No events yet.' }));` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 634 | `    recent.forEach(e => secBox.append(h('div', { class: 'fvai-audit', text: fmt(e.t) + ' · ' + e.type + (e.detail ? ' · ' + e.detail : '') + ' · ' + e.outcome + ' · ' + e.page }...` | Defines an arrow function, often used as a short callback or reusable operation. |
| 635 | `    secBox.append(h('p', { class: 'fvai-note', text: 'Retention: up to 200 events or 30 days, stored only in this browser. Passwords, names, face data and typed text are never l...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 636 | `      h('div', { class: 'fvai-acts' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 637 | `        btn('Re-run checks', () => renderSecurity()),` | Defines an arrow function, often used as a short callback or reusable operation. |
| 638 | `        btn('Copy report', async () => { try { await navigator.clipboard.writeText(reportText(issues, ev)); typeof toast === 'function' && toast('Report copied'); } catch (e) { ...` | Defines an arrow function, often used as a short callback or reusable operation. |
| 639 | `        btn('Clear audit log', () => { if (isAdminSession() && confirm('Clear the assistant audit log on this device?')) { Audit.clear(); Audit.log('audit_cleared', 'by_admin', ...` | Defines an arrow function, often used as a short callback or reusable operation. |
| 640 | `  }` | Closes the current function, object, array, callback, or expression. |
| 641 | `` | Blank line used to separate related code sections and improve readability. |
| 642 | `  /* ================================================================== welcome + init */` | Comment/documentation for developers; it does not run as application code. |
| 643 | `  function welcome(again) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 644 | `    bot('Hi! I am ' + NAME + '. I know this website\'s ' + PAGE_FILES.length + ' pages and can open them, search them, explain forms and guide you step by step. Type or use the ...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 645 | `      speak: false, note: 'I am a local, rule-based assistant: no external AI is connected and nothing you type is sent anywhere. I never register people, change attendance, del...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 646 | `    });` | Closes the current function, object, array, callback, or expression. |
| 647 | `  }` | Closes the current function, object, array, callback, or expression. |
| 648 | `  function init() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 649 | `    document.body.append(root); document.body.classList.add('fvai-on');` | Reads or updates the browser page, its elements, or browser-provided information. |
| 650 | `    welcome();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 651 | `    const p = takePending();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 652 | `    if (p) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 653 | `      setState('open');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 654 | `      if (p.a === 'arrived') bot('You are now on the ' + Core.PAGES[here].title + ' page. Ask me to explain it any time.', { speak: false });` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 655 | `      else {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 656 | `        const params = {}; ['v', 'page', 'id', 'date', 'session', 'index'].forEach(k => { if (p[k] !== undefined) params[k === 'v' ? 'value' : k] = p[k]; });` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 657 | `        run(p.a, params);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 658 | `      }` | Closes the current function, object, array, callback, or expression. |
| 659 | `    }` | Closes the current function, object, array, callback, or expression. |
| 660 | `  }` | Closes the current function, object, array, callback, or expression. |
| 661 | `  if (document.readyState === 'loading') on(document, 'DOMContentLoaded', init); else init();` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 662 | `` | Blank line used to separate related code sections and improve readability. |
| 663 | `  on(window, 'pagehide', e => { stopListening(); stopSpeaking(); if (!e.persisted) cleanups.splice(0).forEach(f => { try { f(); } catch (err) { /* ignore */ } }); }); // keep li...` | Defines an arrow function, often used as a short callback or reusable operation. |
| 664 | `  window.FVAssistant = Object.freeze({ open: () => setState('open'), close: () => setState('closed') });` | Reads or updates the browser page, its elements, or browser-provided information. |
| 665 | `})();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |

## `js/attendance.js`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `/* Multi-face scan with the original local-storage flow and optional server-verified MongoDB attendance. */` | Comment/documentation for developers; it does not run as application code. |
| 2 | `(function () {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 3 | `  const REQUIRED = 2;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 4 | `  const video = $('video'), overlay = $('overlay');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 5 | `  let running = false, ready = false, streaks = new Map(), unknownStreaks = new Map();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 6 | `  let serverUser = null, serverSocket = null, geoConfig = null, latestGps = null, gpsWatch = null, teacherReady = false;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 7 | `  const pendingServer = new Set(), lastAttempt = new Map(), remoteLabels = new Map(), liveRows = new Map();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 8 | `  const say = (message, type) => setStatus($('status'), message, type \|\| '');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 9 | `  const session = () => 'General';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 10 | `  const serverSessionId = () => $('serverSession')?.value \|\| '';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 11 | `  const onlineMode = () => Boolean(serverUser && serverSessionId());` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 12 | `  const todayKolkata = () => {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 13 | `    const parts = new Intl.DateTimeFormat('en', { timeZone: 'Asia/Kolkata', year: 'numeric', month: '2-digit', day: '2-digit' }).formatToParts(new Date());` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 14 | `    const value = Object.fromEntries(parts.map(part => [part.type, part.value]));` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 15 | `    return \`${value.year}-${value.month}-${value.day}\`;` | Returns a result or changes the current program flow. |
| 16 | `  };` | Closes the current function, object, array, callback, or expression. |
| 17 | `` | Blank line used to separate related code sections and improve readability. |
| 18 | `  function render() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 19 | `    const localRows = DB.logs().filter(row => row.date === DB.today()).reverse().map(row => ({` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 20 | `      key: \`local:${row.id}:${row.session \|\| 'General'}\`, name: row.name, roll: row.roll, session: row.session \|\| 'General', time: row.time` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 21 | `    }));` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 22 | `    const serverRows = [...liveRows.values()].filter(row => row.date === todayKolkata()).map(row => ({` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 23 | `      key: \`server:${row._id}\`, name: row.student?.name \|\| 'Student', roll: row.student?.roll \|\| '',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 24 | `      session: row.session?.label \|\| row.session?.className \|\| 'Server session',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 25 | `      time: row.checkIn ? new Date(row.checkIn).toLocaleTimeString('en-IN', { timeZone: 'Asia/Kolkata' }) : ''` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 26 | `    }));` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 27 | `    const rows = [...serverRows, ...localRows];` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 28 | `    const distinct = new Set(rows.map(row => row.roll \|\| row.name));` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 29 | `    $('present').textContent = \`${distinct.size} present\`;` | Reads or updates the browser page, its elements, or browser-provided information. |
| 30 | `    const batch = $('batchStatus'); if (batch) batch.textContent = \`Today's verified attendance: ${distinct.size} student(s). Multiple faces can be processed during one camera ...` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 31 | `    $('list').innerHTML = rows.length` | Reads or updates the browser page, its elements, or browser-provided information. |
| 32 | `      ? rows.map(row => \`<tr data-row="${esc(row.key)}"><td>${esc(row.name)}</td><td>${esc(row.roll)}</td><td>${esc(row.session)}</td><td>${esc(row.time)}</td></tr>\`).join('')` | Defines an arrow function, often used as a short callback or reusable operation. |
| 33 | `      : '<tr><td colspan="4">No one marked yet.</td></tr>';` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 34 | `  }` | Closes the current function, object, array, callback, or expression. |
| 35 | `` | Blank line used to separate related code sections and improve readability. |
| 36 | `  function result(kind, best, serverStudent) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 37 | `    const node = $('result');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 38 | `    const person = serverStudent \|\| best?.person;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 39 | `    const pct = best ? Math.round(best.similarity * 100) : 0;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 40 | `    const info = best ? \`<div class="muted">Distance ${best.distance.toFixed(2)} · cosine similarity ${pct}%</div>\` : '';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 41 | `    if (kind === 'new' \|\| kind === 'dup') {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 42 | `      node.className = 'result ok';` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 43 | `      node.innerHTML = \`<span class="badge ok">${kind === 'new' ? 'Marked present' : 'Already present'}</span><div class="big">${esc(person?.name \|\| 'Student')}</div><div cla...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 44 | `    } else if (kind === 'ambiguous') {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 45 | `      node.className = 'result bad';` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 46 | `      node.innerHTML = '<span class="badge warn">Not sure</span><div class="big">Two people look similar</div><div class="muted">Move closer, face the camera and try again.</div>';` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 47 | `    } else if (kind === 'unknown') {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 48 | `      node.className = 'result bad';` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 49 | `      node.innerHTML = \`<span class="badge bad">Not recognised</span><div class="big">Unknown face</div><div class="muted">${onlineMode() ? 'GUARDGEN has received a review noti...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 50 | `    } else if (kind === 'error') {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 51 | `      node.className = 'result bad';` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 52 | `      node.innerHTML = \`<span class="badge bad">Server attendance not saved</span><div class="muted">${esc(String(serverStudent \|\| 'Request failed'))}</div>\`;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 53 | `    }` | Closes the current function, object, array, callback, or expression. |
| 54 | `  }` | Closes the current function, object, array, callback, or expression. |
| 55 | `` | Blank line used to separate related code sections and improve readability. |
| 56 | `  function markLocal(best, serverStudent) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 57 | `    const localPerson = best.person;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 58 | `    const serverName = serverStudent?.name \|\| localPerson.name;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 59 | `    const serverRoll = serverStudent?.roll \|\| localPerson.roll;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 60 | `    const selected = $('serverSession')?.selectedOptions?.[0];` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 61 | `    const sessionName = onlineMode() ? \`${selected.textContent}\` : session();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 62 | `    const logs = DB.logs();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 63 | `    if (logs.some(row => row.id === localPerson.id && row.date === DB.today() && row.session === sessionName)) return 'dup';` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 64 | `    const now = new Date();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 65 | `    logs.push({ id: localPerson.id, name: serverName, roll: serverRoll, cls: localPerson.cls \|\| '', session: sessionName, date: DB.today(),` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 66 | `      time: now.toLocaleTimeString('en-IN', { timeZone: 'Asia/Kolkata' }), timestamp: now.toISOString(),` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 67 | `      distance: +best.distance.toFixed(3), similarity: +best.similarity.toFixed(3), verificationMethod: onlineMode() ? 'face-server' : 'face-local', gps: null });` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 68 | `    if (!DB.save('logs', logs)) return 'dup';` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 69 | `    render(); beep(); toast(\`Attendance saved for ${serverName}\`);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 70 | `    return 'new';` | Returns a result or changes the current program flow. |
| 71 | `  }` | Closes the current function, object, array, callback, or expression. |
| 72 | `` | Blank line used to separate related code sections and improve readability. |
| 73 | `  async function postToServer(embedding, key, best) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 74 | `    if (!onlineMode() \|\| pendingServer.has(key) \|\| remoteLabels.has(key)) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 75 | `    const now = Date.now();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 76 | `    if (now - (lastAttempt.get(key) \|\| 0) < 2500) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 77 | `    pendingServer.add(key); lastAttempt.set(key, now);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 78 | `    try {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 79 | `      let gps = latestGps;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 80 | `      if (!gps) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 81 | `        say('Location is required for verified server attendance. Allow location access and wait for a GPS fix.', 'bad');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 82 | `        if (gpsWatch === null) startAttendanceGps();` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 83 | `        return;` | Returns a result or changes the current program flow. |
| 84 | `      }` | Closes the current function, object, array, callback, or expression. |
| 85 | `      const response = await api('/attendance/recognize', { method: 'POST', body: JSON.stringify({ sessionId: serverSessionId(), embedding, ...(gps ? { gps } : {}) }) });` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 86 | `      if (response.status === 'marked') {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 87 | `        const kind = 'new';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 88 | `        if (response.attendance) { liveRows.set(response.attendance._id, response.attendance); render(); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 89 | `        result(kind, best, response.student);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 90 | `        remoteLabels.set(key, \`${response.student.name} · Present\`);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 91 | `      } else if (response.status === 'duplicate') {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 92 | `        result('dup', best, response.student);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 93 | `        const currentRows = await api(\`/attendance?date=${encodeURIComponent(todayKolkata())}&sessionId=${encodeURIComponent(serverSessionId())}\`);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 94 | `        currentRows.forEach(row => liveRows.set(row._id, row)); render();` | Defines an arrow function, often used as a short callback or reusable operation. |
| 95 | `        remoteLabels.set(key, \`${response.student.name} · Already present\`);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 96 | `      } else if (response.status === 'ambiguous') {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 97 | `        result('ambiguous'); remoteLabels.set(key, 'Ambiguous server match');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 98 | `      } else {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 99 | `        result('unknown'); remoteLabels.set(key, 'Unknown · GUARDGEN notified');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 100 | `      }` | Closes the current function, object, array, callback, or expression. |
| 101 | `    } catch (error) {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 102 | `      result('error', null, error.message);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 103 | `      remoteLabels.set(key, 'Server error');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 104 | `      say(error.message, 'bad');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 105 | `    } finally {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 106 | `      pendingServer.delete(key);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 107 | `      setTimeout(() => remoteLabels.delete(key), 30000);` | Defines an arrow function, often used as a short callback or reusable operation. |
| 108 | `    }` | Closes the current function, object, array, callback, or expression. |
| 109 | `  }` | Closes the current function, object, array, callback, or expression. |
| 110 | `` | Blank line used to separate related code sections and improve readability. |
| 111 | `  async function setupServerAttendance() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 112 | `    if (typeof token === 'undefined' \|\| !token \|\| typeof api !== 'function') {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 113 | `      say('Teacher sign-in is required. Redirecting to teacher login…', 'bad');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 114 | `      location.replace('teacher-login.html?next=attendance.html');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 115 | `      return false;` | Returns a result or changes the current program flow. |
| 116 | `    }` | Closes the current function, object, array, callback, or expression. |
| 117 | `    try {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 118 | `      const meResponse = await api('/me');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 119 | `      if (meResponse.user?.role !== 'teacher') {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 120 | `        say('Access denied. Only an authenticated teacher can take attendance.', 'bad');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 121 | `        location.replace(meResponse.user?.role === 'admin' ? 'admin-dashboard.html' : 'teacher-login.html?reason=teacher-only');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 122 | `        return false;` | Returns a result or changes the current program flow. |
| 123 | `      }` | Closes the current function, object, array, callback, or expression. |
| 124 | `      serverUser = meResponse.user;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 125 | `      const wrapper = $('serverAttendance');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 126 | `      wrapper.hidden = false;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 127 | `      const selector = $('serverSession');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 128 | `      const loadSessions = async (selectId) => {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 129 | `        const sessions = await api('/sessions?status=open');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 130 | `        selector.innerHTML = '<option value="">Select an open class session…</option>' + sessions.map(item => \`<option value="${esc(item._id)}">${esc(item.className)} · ${esc(i...` | Defines an arrow function, often used as a short callback or reusable operation. |
| 131 | `        const wanted = selectId \|\| (sessions.length === 1 ? sessions[0]._id : '');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 132 | `        if (wanted && sessions.some(item => item._id === wanted)) selector.value = wanted;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 133 | `        $('endSession').disabled = !selector.value;` | Reads or updates the browser page, its elements, or browser-provided information. |
| 134 | `        return sessions;` | Returns a result or changes the current program flow. |
| 135 | `      };` | Closes the current function, object, array, callback, or expression. |
| 136 | `      selector.onchange = () => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 137 | `        streaks.clear(); unknownStreaks.clear(); remoteLabels.clear(); lastAttempt.clear();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 138 | `        $('endSession').disabled = !selector.value;` | Reads or updates the browser page, its elements, or browser-provided information. |
| 139 | `        say(selector.value ? 'Class session selected. Multi-face camera attendance is ready.' : 'Select an open class session to continue.');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 140 | `      };` | Closes the current function, object, array, callback, or expression. |
| 141 | `      await loadSessions();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 142 | `      const classes = [...new Set((serverUser.classes \|\| []).filter(Boolean))].sort((a, b) => a.localeCompare(b));` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 143 | `      $('newSessionBox').hidden = false;` | Reads or updates the browser page, its elements, or browser-provided information. |
| 144 | `      $('newClass').innerHTML = '<option value="">Choose your class…</option>' + classes.map(name => \`<option value="${esc(name)}">${esc(name)}</option>\`).join('');` | Reads or updates the browser page, its elements, or browser-provided information. |
| 145 | `      if (classes.length === 1) $('newClass').value = classes[0];` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 146 | `      if (!classes.length) say('No classes are assigned to your account yet. Ask an administrator to assign a class.', 'bad');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 147 | `      $('newSession').onclick = async () => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 148 | `        const className = $('newClass').value;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 149 | `        if (!className) return say('Choose one of your assigned classes first.', 'bad');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 150 | `        $('newSession').disabled = true;` | Reads or updates the browser page, its elements, or browser-provided information. |
| 151 | `        try {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 152 | `          const created = await api('/sessions', { method: 'POST', body: JSON.stringify({ className, label: $('newLabel').value.trim() }) });` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 153 | `          await loadSessions(created._id); $('newLabel').value = '';` | Reads or updates the browser page, its elements, or browser-provided information. |
| 154 | `          streaks.clear(); unknownStreaks.clear(); remoteLabels.clear(); lastAttempt.clear();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 155 | `          say(\`Session started for ${className}. Press Start class scan.\`, 'ok');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 156 | `        } catch (error) { say(error.message, 'bad'); }` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 157 | `        finally { $('newSession').disabled = false; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 158 | `      };` | Closes the current function, object, array, callback, or expression. |
| 159 | `      $('endSession').onclick = async () => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 160 | `        if (!selector.value) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 161 | `        try {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 162 | `          if (running) stopAll();` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 163 | `          await api(\`/sessions/${encodeURIComponent(selector.value)}/stop\`, { method: 'PATCH', body: '{}' });` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 164 | `          await loadSessions(); say('Session ended.', 'ok');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 165 | `        } catch (error) { say(error.message, 'bad'); }` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 166 | `      };` | Closes the current function, object, array, callback, or expression. |
| 167 | `      const config = await api('/geofence'); geoConfig = config;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 168 | `      const existing = await api(\`/attendance?date=${encodeURIComponent(todayKolkata())}\`);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 169 | `      existing.forEach(row => liveRows.set(row._id, row)); render();` | Defines an arrow function, often used as a short callback or reusable operation. |
| 170 | `      $('enableAttendanceGps').onclick = startAttendanceGps;` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 171 | `      if (typeof connectSocket === 'function') serverSocket = connectSocket(row => {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 172 | `        if (row.date === todayKolkata()) { liveRows.set(row._id, row); render(); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 173 | `      });` | Closes the current function, object, array, callback, or expression. |
| 174 | `      teacherReady = true;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 175 | `      say(\`Teacher verified: ${serverUser.name \|\| serverUser.email}. Select your open class session to begin batch attendance.\`);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 176 | `      return true;` | Returns a result or changes the current program flow. |
| 177 | `    } catch (error) {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 178 | `      say(error.message \|\| 'Teacher authentication failed. Please sign in again.', 'bad');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 179 | `      localStorage.removeItem('fv-token');` | Reads or writes browser storage so local interface data can persist on this device. |
| 180 | `      location.replace('teacher-login.html?next=attendance.html');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 181 | `      return false;` | Returns a result or changes the current program flow. |
| 182 | `    }` | Closes the current function, object, array, callback, or expression. |
| 183 | `  }` | Closes the current function, object, array, callback, or expression. |
| 184 | `` | Blank line used to separate related code sections and improve readability. |
| 185 | `  function startAttendanceGps() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 186 | `    if (!navigator.geolocation) return $('attendanceGpsStatus').textContent = 'This browser does not support GPS.';` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 187 | `    if (gpsWatch !== null) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 188 | `    $('attendanceGpsStatus').textContent = 'Waiting for a GPS fix…';` | Reads or updates the browser page, its elements, or browser-provided information. |
| 189 | `    gpsWatch = navigator.geolocation.watchPosition(position => {` | Defines an arrow function, often used as a short callback or reusable operation. |
| 190 | `      latestGps = { lat: position.coords.latitude, lng: position.coords.longitude, accuracy: position.coords.accuracy };` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 191 | `      $('attendanceGpsStatus').textContent = \`Live fix ±${Math.round(latestGps.accuracy)} m · updated ${new Date(position.timestamp).toLocaleTimeString()}\`;` | Reads or updates the browser page, its elements, or browser-provided information. |
| 192 | `    }, error => {` | Defines an arrow function, often used as a short callback or reusable operation. |
| 193 | `      if (error.code === 1) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 194 | `        $('attendanceGpsStatus').textContent = 'Location permission was blocked. Allow location for this site in the browser address bar, then press Enable GPS.';` | Reads or updates the browser page, its elements, or browser-provided information. |
| 195 | `        say('Location access is required to save attendance. Allow it in the browser settings and try again.', 'bad');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 196 | `        if (gpsWatch !== null) navigator.geolocation.clearWatch(gpsWatch);` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 197 | `        gpsWatch = null; latestGps = null;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 198 | `      } else {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 199 | `        $('attendanceGpsStatus').textContent = 'Still looking for a GPS fix… move near a window or outdoors if this takes long.';` | Reads or updates the browser page, its elements, or browser-provided information. |
| 200 | `      }` | Closes the current function, object, array, callback, or expression. |
| 201 | `    }, { enableHighAccuracy: true, timeout: 20000, maximumAge: 5000 });` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 202 | `  }` | Closes the current function, object, array, callback, or expression. |
| 203 | `` | Blank line used to separate related code sections and improve readability. |
| 204 | `  async function scan() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 205 | `    if (!running) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 206 | `    const context = overlay.getContext('2d');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 207 | `    overlay.width = video.videoWidth \|\| 640; overlay.height = video.videoHeight \|\| 480;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 208 | `    context.clearRect(0, 0, overlay.width, overlay.height);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 209 | `    try {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 210 | `      const detections = await faceapi.detectAllFaces(video, new faceapi.TinyFaceDetectorOptions({ inputSize: 320, scoreThreshold: 0.45 }))` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 211 | `        .withFaceLandmarks().withFaceDescriptors();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 212 | `      const seen = new Set(), seenUnknown = new Set();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 213 | `      let recognized = 0, unknown = 0;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 214 | `      for (let index = 0; index < detections.length; index++) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 215 | `        const detection = detections[index], embedding = Array.from(detection.descriptor), box = detection.detection.box;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 216 | `        const quality = faceQuality({ box, embedding, score: detection.detection.score }, video);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 217 | `        const match = quality.ok ? findMatch(embedding) : { status: 'uncertain' };` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 218 | `        let color = '#d99a2b', label = 'Verification pending';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 219 | `        if (!quality.ok) label = quality.msg \|\| 'Face not clear';` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 220 | `        else if (match.status === 'match') {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 221 | `          const person = match.best.person; recognized++; color = '#14866d'; label = \`${person.name} · ${person.roll} · ${Math.round(match.best.similarity * 100)}%\`;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 222 | `          const key = \`known:${person.id}\`; seen.add(key);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 223 | `          const count = (streaks.get(key) \|\| 0) + 1; streaks.set(key, count);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 224 | `          if (onlineMode()) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 225 | `            const remoteKey = \`${serverSessionId()}:student:${person.id}\`;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 226 | `            if (count >= REQUIRED) { label = remoteLabels.get(remoteKey) \|\| 'Server verification pending'; postToServer(embedding, remoteKey, match.best); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 227 | `          } else if (count >= REQUIRED) {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 228 | `            const kind = markLocal(match.best); label = \`${person.name} · ${kind === 'dup' ? 'Already present' : 'Present'}\`;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 229 | `            if (kind === 'new') result('new', match.best);` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 230 | `          }` | Closes the current function, object, array, callback, or expression. |
| 231 | `        } else {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 232 | `          unknown++; color = '#c8432b'; label = match.status === 'ambiguous' ? 'Ambiguous match' : 'Unknown face';` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 233 | `          if (onlineMode()) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 234 | `            const indexKey = \`unknown:${index}\`; seenUnknown.add(indexKey);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 235 | `            const count = (unknownStreaks.get(indexKey) \|\| 0) + 1; unknownStreaks.set(indexKey, count);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 236 | `            const remoteKey = \`${serverSessionId()}:unknown:${index}\`;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 237 | `            if (count >= REQUIRED) { label = remoteLabels.get(remoteKey) \|\| 'Checking server roster…'; postToServer(embedding, remoteKey, null); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 238 | `          }` | Closes the current function, object, array, callback, or expression. |
| 239 | `        }` | Closes the current function, object, array, callback, or expression. |
| 240 | `        context.strokeStyle = color; context.lineWidth = 3; context.strokeRect(box.x, box.y, box.width, box.height);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 241 | `        context.fillStyle = color; context.fillRect(box.x, Math.max(0, box.y - 24), Math.min(box.width, 260), 22);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 242 | `        context.fillStyle = '#fff'; context.font = '13px sans-serif'; context.fillText(label, box.x + 5, Math.max(15, box.y - 8));` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 243 | `      }` | Closes the current function, object, array, callback, or expression. |
| 244 | `      for (const key of [...streaks.keys()]) if (!seen.has(key)) streaks.delete(key);` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 245 | `      for (const key of [...unknownStreaks.keys()]) if (!seenUnknown.has(key)) unknownStreaks.delete(key);` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 246 | `      say(\`Faces: ${detections.length} · Recognized locally: ${recognized} · Unknown/ambiguous: ${unknown} · GPS: ${latestGps ? \`ready ±${Math.round(latestGps.accuracy)} m\` :...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 247 | `      if (!detections.length) say('Looking for faces…');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 248 | `    } catch { say('Detection frame skipped.'); }` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 249 | `    if (running) setTimeout(scan, 350);` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 250 | `  }` | Closes the current function, object, array, callback, or expression. |
| 251 | `` | Blank line used to separate related code sections and improve readability. |
| 252 | `  function stopAll() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 253 | `    running = false; stopCamera(video);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 254 | `    overlay.getContext('2d').clearRect(0, 0, overlay.width, overlay.height);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 255 | `    $('start').textContent = 'Start class scan'; $('flip').disabled = true; say('Stopped.');` | Reads or updates the browser page, its elements, or browser-provided information. |
| 256 | `    if (gpsWatch !== null && navigator.geolocation) navigator.geolocation.clearWatch(gpsWatch);` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 257 | `    gpsWatch = null;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 258 | `    if (serverSocket) { serverSocket.disconnect(); serverSocket = null; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 259 | `    if (window.__fvSocket) { window.__fvSocket.disconnect(); window.__fvSocket = null; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 260 | `  }` | Closes the current function, object, array, callback, or expression. |
| 261 | `` | Blank line used to separate related code sections and improve readability. |
| 262 | `  loadModels().then(() => { ready = true; say('Models ready. Press Start scanning.'); })` | Defines an arrow function, often used as a short callback or reusable operation. |
| 263 | `    .catch(() => say('Could not load the face models. Check your internet connection and reload.', 'bad'));` | Defines an arrow function, often used as a short callback or reusable operation. |
| 264 | `  $('start').onclick = async () => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 265 | `    if (running) return stopAll();` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 266 | `    if (!teacherReady \|\| serverUser?.role !== 'teacher') return say('Only a signed-in teacher can operate the attendance camera.', 'bad');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 267 | `    if (!serverSessionId()) return say('Select an open class session before starting the camera.', 'bad');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 268 | `    if (!ready) return say('Face models are still loading…');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 269 | `    startAttendanceGps(); // asks for location permission together with the camera` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 270 | `    try { await startCamera(video); } catch (error) { return say(cameraError(error), 'bad'); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 271 | `    running = true; streaks.clear(); unknownStreaks.clear();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 272 | `    $('start').textContent = 'Stop scanning'; $('flip').disabled = false; scan();` | Reads or updates the browser page, its elements, or browser-provided information. |
| 273 | `  };` | Closes the current function, object, array, callback, or expression. |
| 274 | `  document.addEventListener('camerastopped', () => { if (running) stopAll(); });` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 275 | `  $('flip').onclick = async () => { try { await flipCamera(video); } catch (error) { say(cameraError(error), 'bad'); } };` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 276 | `  window.addEventListener('pagehide', () => { if (gpsWatch !== null && navigator.geolocation) navigator.geolocation.clearWatch(gpsWatch); });` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 277 | `  setupServerAttendance();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 278 | `  render();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 279 | `})();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |

## `js/config.js`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `/* FaceVector API URL configuration.` | Comment/documentation for developers; it does not run as application code. |
| 2 | `   GitHub Pages is static hosting and cannot run the Node/MongoDB API.` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 3 | `   Set the repository Actions secret FV_SERVER_URL to your deployed HTTPS API URL.` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 4 | `*/` | Comment/documentation for developers; it does not run as application code. |
| 5 | `(function () {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 6 | `  const current = window.location;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 7 | `  const isLocalHost = ['localhost', '127.0.0.1'].includes(current.hostname);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 8 | `  const isLocalPreview = isLocalHost && current.port && current.port !== '3000';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 9 | `  const isGitHubPages = current.hostname.endsWith('.github.io');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 10 | `  const defaultApi = isLocalPreview ? 'http://127.0.0.1:3000' : '';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 11 | `  window.FV_SERVER_URL = (window.FV_SERVER_URL \|\| defaultApi).replace(/\/$/, '');` | Reads or updates the browser page, its elements, or browser-provided information. |
| 12 | `  window.FV_SERVER_CONFIG_ERROR = isGitHubPages && !window.FV_SERVER_URL` | Reads or updates the browser page, its elements, or browser-provided information. |
| 13 | `    ? 'GitHub Pages only hosts the website files. Deploy the FaceVector Node API to a backend host, then add its HTTPS URL as the GitHub repository Actions secret FV_SERVER_URL ...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 14 | `    : '';` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 15 | `})();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |

## `js/face.js`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `/* Camera + 128-D face embeddings (face-api.js, runs fully in the browser)` | Comment/documentation for developers; it does not run as application code. |
| 2 | `   + distance/similarity maths + 2D projection (PCA) for the map. */` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 3 | `` | Blank line used to separate related code sections and improve readability. |
| 4 | `const MODEL_URL = 'https://cdn.jsdelivr.net/npm/@vladmandic/face-api@1.7.13/model/';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 5 | `let stream = null, facing = 'user', modelsPromise = null;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 6 | `` | Blank line used to separate related code sections and improve readability. |
| 7 | `function loadModels() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 8 | `  if (typeof faceapi === 'undefined') return Promise.reject(new Error('face-api.js did not load'));` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 9 | `  if (!modelsPromise) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 10 | `    modelsPromise = Promise.all([` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 11 | `      faceapi.nets.tinyFaceDetector.loadFromUri(MODEL_URL),` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 12 | `      faceapi.nets.faceLandmark68Net.loadFromUri(MODEL_URL),` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 13 | `      faceapi.nets.faceRecognitionNet.loadFromUri(MODEL_URL)` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 14 | `    ]).catch(e => { modelsPromise = null; throw e; });` | Defines an arrow function, often used as a short callback or reusable operation. |
| 15 | `  }` | Closes the current function, object, array, callback, or expression. |
| 16 | `  return modelsPromise;` | Returns a result or changes the current program flow. |
| 17 | `}` | Closes the current function, object, array, callback, or expression. |
| 18 | `` | Blank line used to separate related code sections and improve readability. |
| 19 | `/* ---------- Camera: laptop webcam, phone front camera, phone back camera ---------- */` | Comment/documentation for developers; it does not run as application code. |
| 20 | `let cameraCount = 0;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 21 | `` | Blank line used to separate related code sections and improve readability. |
| 22 | `function isBackCamera(track, mode) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 23 | `  const st = track.getSettings ? track.getSettings() : {};` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 24 | `  if (st.facingMode) return st.facingMode === 'environment';` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 25 | `  if (/back\|rear\|environment/i.test(track.label \|\| '')) return true;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 26 | `  return false; // laptop webcams report nothing: treat as a front (mirrored) camera` | Returns a result or changes the current program flow. |
| 27 | `}` | Closes the current function, object, array, callback, or expression. |
| 28 | `` | Blank line used to separate related code sections and improve readability. |
| 29 | `async function startCamera(video, mode = facing, deviceId = null) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 30 | `  if (!navigator.mediaDevices \|\| !navigator.mediaDevices.getUserMedia) throw Object.assign(new Error('unsupported'), { name: 'Unsupported' });` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 31 | `  if (!window.isSecureContext) throw Object.assign(new Error('insecure'), { name: 'Insecure' });` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 32 | `  await ensureCameraConsent();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 33 | `  stopCamera(video);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 34 | `  facing = mode;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 35 | `  const size = { width: { ideal: 640 }, height: { ideal: 480 } };` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 36 | `  // try the exact camera first, then relax: exact side -> preferred side -> any camera` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 37 | `  const tries = deviceId` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 38 | `    ? [{ ...size, deviceId: { exact: deviceId } }]` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 39 | `    : [{ ...size, facingMode: { exact: mode } }, { ...size, facingMode: { ideal: mode } }, true];` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 40 | `  let lastErr = null;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 41 | `  for (const v of tries) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 42 | `    try { stream = await navigator.mediaDevices.getUserMedia({ video: v, audio: false }); break; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 43 | `    catch (e) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 44 | `      lastErr = e;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 45 | `      if (e.name === 'NotAllowedError' \|\| e.name === 'SecurityError') { showCameraDialog('denied'); throw e; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 46 | `      if (!['OverconstrainedError', 'ConstraintNotSatisfiedError', 'NotFoundError', 'TypeError'].includes(e.name)) throw e; // permission denied, camera busy...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 47 | `    }` | Closes the current function, object, array, callback, or expression. |
| 48 | `  }` | Closes the current function, object, array, callback, or expression. |
| 49 | `  if (!stream) throw lastErr \|\| new Error('no camera');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 50 | `` | Blank line used to separate related code sections and improve readability. |
| 51 | `  const track = stream.getVideoTracks()[0];` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 52 | `  track.addEventListener('ended', () => { stopCamera(video); document.dispatchEvent(new Event('camerastopped')); });` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 53 | `  video.setAttribute('playsinline', ''); video.muted = true; video.srcObject = stream;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 54 | `  await video.play();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 55 | `  const back = isBackCamera(track, mode);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 56 | `  facing = back ? 'environment' : 'user';` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 57 | `  const box = video.closest('.cam');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 58 | `  if (box) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 59 | `    box.classList.toggle('back', back);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 60 | `    const ph = box.querySelector('.ph'); if (ph) ph.hidden = true;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 61 | `    if (!box.querySelector('.live')) { const l = document.createElement('div'); l.className = 'live'; l.textContent = 'LIVE'; box.appendChild(l); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 62 | `  }` | Closes the current function, object, array, callback, or expression. |
| 63 | `  try { localStorage.setItem('fv-cam-ok', '1'); } catch (e) { /* optional */ }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 64 | `  await fillCameraList(track);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 65 | `}` | Closes the current function, object, array, callback, or expression. |
| 66 | `` | Blank line used to separate related code sections and improve readability. |
| 67 | `function stopCamera(video) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 68 | `  if (stream) stream.getTracks().forEach(t => t.stop());` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 69 | `  stream = null; video.srcObject = null;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 70 | `  const box = video.closest('.cam');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 71 | `  if (box) { const ph = box.querySelector('.ph'); if (ph) ph.hidden = false; const l = box.querySelector('.live'); if (l) l.remove(); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 72 | `}` | Closes the current function, object, array, callback, or expression. |
| 73 | `` | Blank line used to separate related code sections and improve readability. |
| 74 | `async function flipCamera(video) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 75 | `  if (cameraCount < 2) throw Object.assign(new Error('single'), { name: 'SingleCamera' });` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 76 | `  return startCamera(video, facing === 'user' ? 'environment' : 'user');` | Returns a result or changes the current program flow. |
| 77 | `}` | Closes the current function, object, array, callback, or expression. |
| 78 | `` | Blank line used to separate related code sections and improve readability. |
| 79 | `// Fills the optional <select id="camsel"> so a laptop with several cameras can pick one.` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 80 | `async function fillCameraList(track) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 81 | `  try {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 82 | `    const cams = (await navigator.mediaDevices.enumerateDevices()).filter(d => d.kind === 'videoinput');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 83 | `    cameraCount = cams.length;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 84 | `    const sel = document.getElementById('camsel'); if (!sel) return;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 85 | `    sel.innerHTML = cams.map((c, i) => \`<option value="${esc(c.deviceId)}">${esc(c.label \|\| 'Camera ' + (i + 1))}</option>\`).join('');` | Defines an arrow function, often used as a short callback or reusable operation. |
| 86 | `    const cur = track.getSettings && track.getSettings().deviceId;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 87 | `    if (cur) sel.value = cur;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 88 | `    sel.hidden = cams.length < 2;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 89 | `  } catch (e) { cameraCount = 2; /* cannot list cameras: allow the Switch button anyway */ }` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 90 | `}` | Closes the current function, object, array, callback, or expression. |
| 91 | `` | Blank line used to separate related code sections and improve readability. |
| 92 | `document.addEventListener('DOMContentLoaded', () => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 93 | `  const sel = document.getElementById('camsel'), video = document.getElementById('video');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 94 | `  if (sel && video) sel.onchange = async () => {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 95 | `    try { await startCamera(video, facing, sel.value); } catch (e) { const s = document.getElementById('status'); if (s) setStatus(s, cameraError(e), 'bad'); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 96 | `  };` | Closes the current function, object, array, callback, or expression. |
| 97 | `});` | Closes the current function, object, array, callback, or expression. |
| 98 | `` | Blank line used to separate related code sections and improve readability. |
| 99 | `// privacy + battery: release the camera when the page is hidden or closed` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 100 | `document.addEventListener('visibilitychange', () => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 101 | `  if (document.hidden && stream) { const v = document.getElementById('video'); if (v) stopCamera(v); document.dispatchEvent(new Event('camerastopped')); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 102 | `});` | Closes the current function, object, array, callback, or expression. |
| 103 | `window.addEventListener('pagehide', () => { if (stream) stream.getTracks().forEach(t => t.stop()); });` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 104 | `` | Blank line used to separate related code sections and improve readability. |
| 105 | `` | Blank line used to separate related code sections and improve readability. |
| 106 | `/* ---------- Camera permission notification (asks nicely BEFORE the browser prompt) ---------- */` | Comment/documentation for developers; it does not run as application code. |
| 107 | `async function cameraPermissionState() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 108 | `  try { if (navigator.permissions && navigator.permissions.query) return (await navigator.permissions.query({ name: 'camera' })).state; } catch (e) { /* Safari etc. */ }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 109 | `  try { return localStorage.getItem('fv-cam-ok') ? 'granted' : 'prompt'; } catch (e) { return 'prompt'; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 110 | `}` | Closes the current function, object, array, callback, or expression. |
| 111 | `` | Blank line used to separate related code sections and improve readability. |
| 112 | `function showCameraDialog(kind) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 113 | `  return new Promise(resolve => {` | Returns a result or changes the current program flow. |
| 114 | `    document.getElementById('camdlg')?.remove();` | Reads or updates the browser page, its elements, or browser-provided information. |
| 115 | `    const denied = kind === 'denied';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 116 | `    const wrap = document.createElement('div');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 117 | `    wrap.id = 'camdlg'; wrap.className = 'dlg-back';` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 118 | `    wrap.innerHTML = \`<div class="dlg" role="dialog" aria-modal="true" aria-labelledby="camdlgT">` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 119 | `      <div class="dlg-ico" aria-hidden="true">${denied ? '&#128683;' : '&#128247;'}</div>` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 120 | `      <h2 id="camdlgT">${denied ? 'Camera access is blocked' : 'Allow camera access'}</h2>` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 121 | `      ${denied ? \`<p>The browser is blocking the camera for this site. Turn it on, then press <b>Try again</b>:</p>` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 122 | `        <ul class="clean">` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 123 | `          <li><b>Chrome / Edge (laptop):</b> click the lock icon next to the address, set <b>Camera</b> to <b>Allow</b>.</li>` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 124 | `          <li><b>Chrome (Android):</b> lock icon &rarr; <b>Permissions</b> &rarr; <b>Camera</b> &rarr; Allow.</li>` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 125 | `          <li><b>Safari (iPhone):</b> <b>aA</b> menu &rarr; <b>Website Settings</b> &rarr; <b>Camera</b> &rarr; Allow.</li>` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 126 | `          <li><b>Firefox:</b> click the camera icon in the address bar and remove the block.</li>` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 127 | `        </ul>\`` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 128 | `      : \`<p>FaceVector needs your camera to see the face and mark attendance. Your browser will now ask for permission: please choose <b>Allow</b>.</p>` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 129 | `        <ul class="clean"><li>Camera video is processed on this device and is never uploaded or recorded.</li><li>If you explicitly opt in while signed in, the 128-number face v...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 130 | `      <div class="row"><button class="btn" id="camdlgOk">${denied ? 'Try again' : 'Allow camera'}</button><button class="btn alt" id="camdlgNo">${denied ? 'Close' : 'Not now'}</...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 131 | `    </div>\`;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 132 | `    document.body.appendChild(wrap);` | Reads or updates the browser page, its elements, or browser-provided information. |
| 133 | `    const done = v => { wrap.remove(); document.removeEventListener('keydown', onKey); resolve(v); };` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 134 | `    const onKey = e => { if (e.key === 'Escape') done(false); };` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 135 | `    document.addEventListener('keydown', onKey);` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 136 | `    wrap.querySelector('#camdlgOk').onclick = () => done(true);` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 137 | `    wrap.querySelector('#camdlgNo').onclick = () => done(false);` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 138 | `    wrap.onclick = e => { if (e.target === wrap) done(false); };` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 139 | `    wrap.querySelector('#camdlgOk').focus();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 140 | `  });` | Closes the current function, object, array, callback, or expression. |
| 141 | `}` | Closes the current function, object, array, callback, or expression. |
| 142 | `` | Blank line used to separate related code sections and improve readability. |
| 143 | `async function ensureCameraConsent() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 144 | `  const st = await cameraPermissionState();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 145 | `  if (st === 'granted') return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 146 | `  if (st === 'denied') {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 147 | `    // Let the user open site settings, enable the camera, and then retry.` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 148 | `    if (!(await showCameraDialog('denied'))) throw Object.assign(new Error('cancelled'), { name: 'Cancelled' });` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 149 | `    const afterSettings = await cameraPermissionState();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 150 | `    if (afterSettings === 'denied') throw Object.assign(new Error('denied'), { name: 'NotAllowedError' });` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 151 | `    return;` | Returns a result or changes the current program flow. |
| 152 | `  }` | Closes the current function, object, array, callback, or expression. |
| 153 | `  if (!(await showCameraDialog('ask'))) throw Object.assign(new Error('cancelled'), { name: 'Cancelled' });` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 154 | `}` | Closes the current function, object, array, callback, or expression. |
| 155 | `` | Blank line used to separate related code sections and improve readability. |
| 156 | `function cameraError(e) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 157 | `  if (!window.isSecureContext \|\| (e && e.name === 'Insecure')) return 'Camera needs a secure page. Open this site with https:// or localhost.';` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 158 | `  switch (e && e.name) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 159 | `    case 'Cancelled': return 'Camera not started. Press Start camera and choose Allow camera.';` | Selects the matching branch of a switch statement. |
| 160 | `    case 'Unsupported': return 'This browser does not support camera access. Use a current Chrome, Edge, Firefox or Safari.';` | Selects the matching branch of a switch statement. |
| 161 | `    case 'SingleCamera': return 'This device has only one camera.';` | Selects the matching branch of a switch statement. |
| 162 | `    case 'NotAllowedError': case 'SecurityError': return 'Camera permission was denied. Allow camera access in the browser address bar or site settings, then try again.';` | Selects the matching branch of a switch statement. |
| 163 | `    case 'NotFoundError': case 'OverconstrainedError': return 'No camera found on this device.';` | Selects the matching branch of a switch statement. |
| 164 | `    case 'NotReadableError': case 'AbortError': return 'The camera is being used by another app. Close it and try again.';` | Selects the matching branch of a switch statement. |
| 165 | `    default: return 'Could not open the camera. Try again.';` | Selects the matching branch of a switch statement. |
| 166 | `  }` | Closes the current function, object, array, callback, or expression. |
| 167 | `}` | Closes the current function, object, array, callback, or expression. |
| 168 | `` | Blank line used to separate related code sections and improve readability. |
| 169 | `/* ---------- Embedding ---------- */` | Comment/documentation for developers; it does not run as application code. |
| 170 | `// Returns {embedding:[128 numbers], box, score} or null when no face is found.` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 171 | `async function getEmbedding(video) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 172 | `  if (!video.videoWidth) return null;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 173 | `  const r = await faceapi.detectSingleFace(video, new faceapi.TinyFaceDetectorOptions({ inputSize: 320, scoreThreshold: 0.5 }))` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 174 | `    .withFaceLandmarks().withFaceDescriptor();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 175 | `  return r ? { embedding: Array.from(r.descriptor), box: r.detection.box, score: r.detection.score } : null;` | Returns a result or changes the current program flow. |
| 176 | `}` | Closes the current function, object, array, callback, or expression. |
| 177 | `` | Blank line used to separate related code sections and improve readability. |
| 178 | `// Rejects blurry / tiny / badly lit faces instead of guessing.` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 179 | `function faceQuality(r, video) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 180 | `  if (r.score < 0.6) return { ok: false, msg: 'Face not clear. Improve the light.' };` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 181 | `  if (r.box.width < video.videoWidth * 0.22) return { ok: false, msg: 'Move closer to the camera.' };` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 182 | `  return { ok: true, msg: 'Good quality' };` | Returns a result or changes the current program flow. |
| 183 | `}` | Closes the current function, object, array, callback, or expression. |
| 184 | `` | Blank line used to separate related code sections and improve readability. |
| 185 | `/* ---------- Distance and similarity ---------- */` | Comment/documentation for developers; it does not run as application code. |
| 186 | `function euclidean(a, b) { let s = 0; for (let i = 0; i < a.length; i++) s += (a[i] - b[i]) ** 2; return Math.sqrt(s); }` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 187 | `function cosine(a, b) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 188 | `  let d = 0, x = 0, y = 0;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 189 | `  for (let i = 0; i < a.length; i++) { d += a[i] * b[i]; x += a[i] * a[i]; y += b[i] * b[i]; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 190 | `  return d / (Math.sqrt(x) * Math.sqrt(y) \|\| 1);` | Returns a result or changes the current program flow. |
| 191 | `}` | Closes the current function, object, array, callback, or expression. |
| 192 | `` | Blank line used to separate related code sections and improve readability. |
| 193 | `// Closest stored sample of every person, sorted nearest first.` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 194 | `function rankPeople(embedding) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 195 | `  return DB.people().map(p => {` | Returns a result or changes the current program flow. |
| 196 | `    let best = null;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 197 | `    for (const e of p.embeddings) { const d = euclidean(embedding, e); if (!best \|\| d < best.distance) best = { distance: d, similarity: cosine(embedding, e) }; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 198 | `    return best && { person: p, distance: best.distance, similarity: best.similarity };` | Returns a result or changes the current program flow. |
| 199 | `  }).filter(Boolean).sort((a, b) => a.distance - b.distance);` | Defines an arrow function, often used as a short callback or reusable operation. |
| 200 | `}` | Closes the current function, object, array, callback, or expression. |
| 201 | `` | Blank line used to separate related code sections and improve readability. |
| 202 | `// status: 'match' \| 'uncertain' (two people too close) \| 'unknown' (too far) \| 'empty'` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 203 | `function findMatch(embedding) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 204 | `  const ranks = rankPeople(embedding), s = DB.settings();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 205 | `  const best = ranks[0], second = ranks[1];` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 206 | `  if (!best) return { status: 'empty' };` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 207 | `  if (best.distance >= s.threshold) return { status: 'unknown', best, second };` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 208 | `  if (second && second.distance - best.distance < s.margin) return { status: 'uncertain', best, second };` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 209 | `  return { status: 'match', best, second };` | Returns a result or changes the current program flow. |
| 210 | `}` | Closes the current function, object, array, callback, or expression. |
| 211 | `` | Blank line used to separate related code sections and improve readability. |
| 212 | `/* ---------- 2D model: PCA squashes 128-D vectors to (x, y) ---------- */` | Comment/documentation for developers; it does not run as application code. |
| 213 | `function buildPCA(X) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 214 | `  const n = X.length, m = X[0].length;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 215 | `  const mean = Array(m).fill(0);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 216 | `  X.forEach(r => r.forEach((v, i) => mean[i] += v / n));` | Defines an arrow function, often used as a short callback or reusable operation. |
| 217 | `  const C = X.map(r => r.map((v, i) => v - mean[i]));` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 218 | `  const comps = [];` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 219 | `  for (let k = 0; k < 2; k++) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 220 | `    let v = Array.from({ length: m }, (_, i) => Math.sin(i * 12.9898 + k * 78.233)); // fixed start = same map every time` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 221 | `    for (let it = 0; it < 80; it++) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 222 | `      const w = Array(m).fill(0);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 223 | `      C.forEach(r => { let s = 0; for (let i = 0; i < m; i++) s += r[i] * v[i]; for (let i = 0; i < m; i++) w[i] += s * r[i]; });` | Defines an arrow function, often used as a short callback or reusable operation. |
| 224 | `      if (k === 1) { let d = 0; for (let i = 0; i < m; i++) d += w[i] * comps[0][i]; for (let i = 0; i < m; i++) w[i] -= d * comps[0][i]; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 225 | `      const len = Math.hypot(...w);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 226 | `      if (!len) break;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 227 | `      v = w.map(x => x / len);` | Defines an arrow function, often used as a short callback or reusable operation. |
| 228 | `    }` | Closes the current function, object, array, callback, or expression. |
| 229 | `    comps.push(v);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 230 | `  }` | Closes the current function, object, array, callback, or expression. |
| 231 | `  const project = r => comps.map(c => { let s = 0; for (let i = 0; i < m; i++) s += (r[i] - mean[i]) * c[i]; return s; });` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 232 | `  return { project, points: X.map(project) };` | Returns a result or changes the current program flow. |
| 233 | `}` | Closes the current function, object, array, callback, or expression. |

## `js/lab.js`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `/* 2D Lab: PCA map of all stored face vectors + test a live face against them. */` | Comment/documentation for developers; it does not run as application code. |
| 2 | `(function () {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 3 | `  const c = $('map'), x = c.getContext('2d'), video = $('video');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 4 | `  const W = c.width, H = c.height, PAD = 60;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 5 | `  const dark = () => Theme.get().resolved === 'dark';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 6 | `  const color = i => 'hsl(' + (i * 67 % 360) + ',' + (dark() ? '70%,62%' : '65%,40%') + ')';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 7 | `  const css = n => Theme.css(n);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 8 | `  let model = null, pts = [], test = null, hover = -1, running = false;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 9 | `  const say = (m, t) => setStatus($('status'), m, t);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 10 | `` | Blank line used to separate related code sections and improve readability. |
| 11 | `  function build() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 12 | `    pts = [];` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 13 | `    DB.people().forEach((p, i) => p.embeddings.forEach((e, j) => pts.push({ e, i, j, name: p.name, roll: p.roll })));` | Defines an arrow function, often used as a short callback or reusable operation. |
| 14 | `    model = pts.length ? buildPCA(pts.map(p => p.e)) : null;` | Defines an arrow function, often used as a short callback or reusable operation. |
| 15 | `    if (model) pts.forEach((p, k) => p.xy = model.points[k]);` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 16 | `    $('legend').innerHTML = DB.people().map((p, i) => \`<span class="chip"><i data-i="${i}"></i>${esc(p.name)}</span>\`).join('');` | Reads or updates the browser page, its elements, or browser-provided information. |
| 17 | `    paintLegend();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 18 | `    $('stats').textContent = pts.length ? \`${DB.people().length} people, ${pts.length} vectors (128-D) shown in 2D\` : 'No data yet';` | Reads or updates the browser page, its elements, or browser-provided information. |
| 19 | `  }` | Closes the current function, object, array, callback, or expression. |
| 20 | `` | Blank line used to separate related code sections and improve readability. |
| 21 | `  function paintLegend() { document.querySelectorAll('#legend i[data-i]').forEach(d => { d.style.background = color(+d.dataset.i); }); }` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 22 | `` | Blank line used to separate related code sections and improve readability. |
| 23 | `  const scale = (v, min, r, size) => r < 1e-9 ? size / 2 : (v - min) / r * size;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 24 | `` | Blank line used to separate related code sections and improve readability. |
| 25 | `  function star(cx, cy, r) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 26 | `    x.beginPath();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 27 | `    for (let k = 0; k < 10; k++) { const a = -Math.PI / 2 + k * Math.PI / 5, d = k % 2 ? r * 0.45 : r; x.lineTo(cx + Math.cos(a) * d, cy + Math.sin(a) * d); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 28 | `    x.closePath(); x.fill(); x.stroke();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 29 | `  }` | Closes the current function, object, array, callback, or expression. |
| 30 | `` | Blank line used to separate related code sections and improve readability. |
| 31 | `  function draw() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 32 | `    x.fillStyle = css('--card'); x.fillRect(0, 0, W, H);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 33 | `    x.strokeStyle = css('--line'); x.lineWidth = 1;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 34 | `    for (let k = 0; k <= 8; k++) { const gx = PAD + k * (W - 2 * PAD) / 8, gy = PAD + k * (H - 2 * PAD) / 8; x.beginPath(); x.moveTo(gx, PAD); x.lineTo(gx, H - PAD); x.moveTo(PA...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 35 | `    x.fillStyle = css('--muted'); x.font = '14px sans-serif'; x.textAlign = 'left';` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 36 | `    x.fillText('PC 1 (x)', W - PAD - 54, H - 24); x.fillText('PC 2 (y)', 14, PAD - 20);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 37 | `    if (!pts.length) { x.fillStyle = css('--muted'); x.font = '16px sans-serif'; x.fillText('No data yet. Register a face to see the map.', PAD, PAD + 20); return; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 38 | `` | Blank line used to separate related code sections and improve readability. |
| 39 | `    const all = pts.map(p => p.xy).concat(test ? [test] : []);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 40 | `    const xs = all.map(a => a[0]), ys = all.map(a => a[1]);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 41 | `    const minx = Math.min(...xs), miny = Math.min(...ys), rx = Math.max(...xs) - minx, ry = Math.max(...ys) - miny;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 42 | `    pts.forEach(p => { p.sx = PAD + scale(p.xy[0], minx, rx, W - 2 * PAD); p.sy = H - PAD - scale(p.xy[1], miny, ry, H - 2 * PAD); });` | Defines an arrow function, often used as a short callback or reusable operation. |
| 43 | `` | Blank line used to separate related code sections and improve readability. |
| 44 | `    const cent = {};` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 45 | `    pts.forEach((p, k) => { (cent[p.i] = cent[p.i] \|\| { sx: 0, sy: 0, n: 0, name: p.name }); cent[p.i].sx += p.sx; cent[p.i].sy += p.sy; cent[p.i].n++; });` | Defines an arrow function, often used as a short callback or reusable operation. |
| 46 | `    Object.values(cent).forEach(o => { o.sx /= o.n; o.sy /= o.n; });` | Defines an arrow function, often used as a short callback or reusable operation. |
| 47 | `` | Blank line used to separate related code sections and improve readability. |
| 48 | `    pts.forEach((p, k) => {` | Defines an arrow function, often used as a short callback or reusable operation. |
| 49 | `      x.fillStyle = color(p.i); x.globalAlpha = hover === k ? 1 : 0.85;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 50 | `      x.beginPath(); x.arc(p.sx, p.sy, hover === k ? 10 : 7, 0, 7); x.fill();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 51 | `      x.globalAlpha = 1;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 52 | `    });` | Closes the current function, object, array, callback, or expression. |
| 53 | `    x.font = 'bold 14px sans-serif'; x.fillStyle = css('--ink');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 54 | `    Object.values(cent).forEach(o => { const w = x.measureText(o.name).width; x.fillText(o.name, o.sx + 12 + w > W - 6 ? o.sx - 12 - w : o.sx + 12, o.sy - 12); }); // keep label...` | Defines an arrow function, often used as a short callback or reusable operation. |
| 55 | `` | Blank line used to separate related code sections and improve readability. |
| 56 | `    if (test) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 57 | `      const tx = PAD + scale(test[0], minx, rx, W - 2 * PAD), ty = H - PAD - scale(test[1], miny, ry, H - 2 * PAD);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 58 | `      x.fillStyle = '#f2b632'; x.strokeStyle = css('--ink'); x.lineWidth = 2; star(tx, ty, 14);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 59 | `      x.fillStyle = css('--ink'); x.fillText('You', tx + 16, ty - 14);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 60 | `    }` | Closes the current function, object, array, callback, or expression. |
| 61 | `  }` | Closes the current function, object, array, callback, or expression. |
| 62 | `` | Blank line used to separate related code sections and improve readability. |
| 63 | `  // Hover / touch: show which sample a dot belongs to` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 64 | `  function onMove(e) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 65 | `    const r = c.getBoundingClientRect(), mx = (e.clientX - r.left) * W / r.width, my = (e.clientY - r.top) * H / r.height;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 66 | `    let best = -1, bd = 18;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 67 | `    pts.forEach((p, k) => { const d = Math.hypot(p.sx - mx, p.sy - my); if (d < bd) { bd = d; best = k; } });` | Defines an arrow function, often used as a short callback or reusable operation. |
| 68 | `    if (best !== hover) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 69 | `      hover = best; draw();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 70 | `      $('hover').textContent = best >= 0 ? \`${pts[best].name} (roll ${pts[best].roll}), sample ${pts[best].j + 1}\` : 'Hover or tap a dot to see whose face sample it is.';` | Reads or updates the browser page, its elements, or browser-provided information. |
| 71 | `    }` | Closes the current function, object, array, callback, or expression. |
| 72 | `  }` | Closes the current function, object, array, callback, or expression. |
| 73 | `  c.addEventListener('pointermove', onMove); c.addEventListener('pointerdown', onMove);` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 74 | `` | Blank line used to separate related code sections and improve readability. |
| 75 | `  /* ---- Test a live face ---- */` | Comment/documentation for developers; it does not run as application code. |
| 76 | `  loadModels().then(() => say('Models ready. Start the camera to test a face.')).catch(() => say('Could not load the face models.', 'bad'));` | Defines an arrow function, often used as a short callback or reusable operation. |
| 77 | `` | Blank line used to separate related code sections and improve readability. |
| 78 | `  $('start').onclick = async () => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 79 | `    if (running) { running = false; stopCamera(video); $('start').textContent = 'Start camera'; $('plot').disabled = true; $('flip').disabled = true; return; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 80 | `    if (!model) return say('Register at least one person first.', 'bad');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 81 | `    try { await loadModels(); await startCamera(video); } catch (e) { return say(cameraError(e), 'bad'); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 82 | `    running = true; $('start').textContent = 'Stop camera'; $('plot').disabled = false; $('flip').disabled = false; say('Camera on. Press Plot my face.', 'ok');` | Reads or updates the browser page, its elements, or browser-provided information. |
| 83 | `  };` | Closes the current function, object, array, callback, or expression. |
| 84 | `  $('flip').onclick = async () => { try { await flipCamera(video); } catch (e) { say(cameraError(e), 'bad'); } };` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 85 | `` | Blank line used to separate related code sections and improve readability. |
| 86 | `  $('plot').onclick = async () => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 87 | `    let r = null; try { r = await getEmbedding(video); } catch (e) { /* handled below */ }` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 88 | `    if (!r) return say('No face found. Face the camera.', 'bad');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 89 | `    test = model.project(r.embedding); draw();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 90 | `    const ranks = rankPeople(r.embedding).slice(0, 3), thr = DB.settings().threshold;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 91 | `    $('vec').textContent = '[' + r.embedding.slice(0, 8).map(v => v.toFixed(2)).join(', ') + ', ... 120 more values]';` | Reads or updates the browser page, its elements, or browser-provided information. |
| 92 | `    $('ranks').innerHTML = ranks.map(k => \`<tr><td>${esc(k.person.name)}</td><td>${k.distance.toFixed(3)}</td><td>${k.similarity.toFixed(3)}</td>` | Reads or updates the browser page, its elements, or browser-provided information. |
| 93 | `      <td><span class="badge ${k.distance < thr ? 'ok' : 'bad'}">${k.distance < thr ? 'close enough' : 'too far'}</span></td></tr>\`).join('');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 94 | `    say('Face plotted as a star on the map.', 'ok');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 95 | `  };` | Closes the current function, object, array, callback, or expression. |
| 96 | `` | Blank line used to separate related code sections and improve readability. |
| 97 | `  document.addEventListener('camerastopped', () => { if (running) { running = false; $('start').textContent = 'Start camera'; $('plot').disabled = true; $('flip').disabled = tru...` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 98 | `  window.addEventListener('themechange', () => { paintLegend(); draw(); }); // map recolours live` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 99 | `` | Blank line used to separate related code sections and improve readability. |
| 100 | `  build(); draw();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 101 | `})();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |

## `js/main.js`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `/* Shared helpers: safe local storage, input validation, navigation, theme panel, toast.` | Comment/documentation for developers; it does not run as application code. |
| 2 | `   The original browser-only attendance flow is retained; server sync is explicit and authenticated. */` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 3 | `'use strict';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 4 | `` | Blank line used to separate related code sections and improve readability. |
| 5 | `const $ = id => document.getElementById(id);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 6 | `const esc = s => String(s ?? '').replace(/[&<>"'\`]/g, c => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;', '\`': '&#96;' }[c]));` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 7 | `` | Blank line used to separate related code sections and improve readability. |
| 8 | `const DEFAULTS = {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 9 | `  threshold: 0.5,   // Euclidean distance: lower = same person` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 10 | `  margin: 0.06,     // best match must beat the 2nd person by this much` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 11 | `  session: 'General'` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 12 | `};` | Closes the current function, object, array, callback, or expression. |
| 13 | `` | Blank line used to separate related code sections and improve readability. |
| 14 | `/* ---------------- Input validation (never trust typed text, files or stored data) ---------------- */` | Comment/documentation for developers; it does not run as application code. |
| 15 | `const Check = {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 16 | `  text(v, max = 60) { return String(v ?? '').replace(/[\u0000-\u001f\u007f<>]/g, '').replace(/\s+/g, ' ').trim().slice(0, max); },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 17 | `  name: v => Check.text(v, 60),` | Defines an arrow function, often used as a short callback or reusable operation. |
| 18 | `  roll(v) { const t = Check.text(v, 30); return /^[A-Za-z0-9][A-Za-z0-9._\-\/ ]*$/.test(t) ? t : ''; },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 19 | `  cls: v => Check.text(v, 40),` | Defines an arrow function, often used as a short callback or reusable operation. |
| 20 | `  num(v, lo, hi, d) { v = Number(v); return Number.isFinite(v) ? Math.min(hi, Math.max(lo, v)) : d; },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 21 | `  embedding: e => Array.isArray(e) && e.length === 128 && e.every(n => typeof n === 'number' && Number.isFinite(n) && Math.abs(n) < 10),` | Defines an arrow function, often used as a short callback or reusable operation. |
| 22 | `  person(p) {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 23 | `    if (!p \|\| typeof p !== 'object') return null;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 24 | `    const embeddings = Array.isArray(p.embeddings) ? p.embeddings.filter(Check.embedding).slice(0, 20) : [];` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 25 | `    const name = Check.name(p.name), roll = Check.roll(p.roll), id = Number(p.id);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 26 | `    if (!embeddings.length \|\| !name \|\| !roll \|\| !Number.isFinite(id)) return null;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 27 | `    return { id, name, roll, cls: Check.cls(p.cls), embeddings, created: Check.text(p.created, 40) };` | Returns a result or changes the current program flow. |
| 28 | `  },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 29 | `  log(l) {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 30 | `    if (!l \|\| typeof l !== 'object') return null;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 31 | `    const id = Number(l.id), date = String(l.date \|\| '');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 32 | `    if (!Number.isFinite(id) \|\| !/^\d{4}-\d{2}-\d{2}$/.test(date)) return null;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 33 | `    return { id, name: Check.name(l.name), roll: Check.text(l.roll, 30), cls: Check.cls(l.cls), session: Check.text(l.session, 40) \|\| 'General',` | Returns a result or changes the current program flow. |
| 34 | `      date, time: Check.text(l.time, 20), distance: Check.num(l.distance, 0, 10, 0), similarity: Check.num(l.similarity, -1, 1, 0) };` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 35 | `  }` | Closes the current function, object, array, callback, or expression. |
| 36 | `};` | Closes the current function, object, array, callback, or expression. |
| 37 | `` | Blank line used to separate related code sections and improve readability. |
| 38 | `const store = {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 39 | `  get(k, fallback) { try { const v = localStorage.getItem(k); return v ? JSON.parse(v) : fallback; } catch (e) { return fallback; } },` | Reads or writes browser storage so local interface data can persist on this device. |
| 40 | `  set(k, v) { try { localStorage.setItem(k, JSON.stringify(v)); return true; } catch (e) { toast('Could not save: browser storage is full or blocked'); return false; } }` | Reads or writes browser storage so local interface data can persist on this device. |
| 41 | `};` | Closes the current function, object, array, callback, or expression. |
| 42 | `` | Blank line used to separate related code sections and improve readability. |
| 43 | `const DB = {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 44 | `  // anything tampered with in the browser storage is dropped instead of crashing or running` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 45 | `  people:   () => { const a = store.get('people', []); return Array.isArray(a) ? a.map(Check.person).filter(Boolean) : []; },` | Defines an arrow function, often used as a short callback or reusable operation. |
| 46 | `  logs:     () => { const a = store.get('logs', []); return Array.isArray(a) ? a.map(Check.log).filter(Boolean) : []; },` | Defines an arrow function, often used as a short callback or reusable operation. |
| 47 | `  settings: () => {` | Defines an arrow function, often used as a short callback or reusable operation. |
| 48 | `    const s = store.get('settings', {}) \|\| {};` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 49 | `    return { threshold: Check.num(s.threshold, 0.3, 0.8, DEFAULTS.threshold), margin: Check.num(s.margin, 0, 0.2, DEFAULTS.margin), session: Check.text(s.session, 40) \|\| DEFAU...` | Returns a result or changes the current program flow. |
| 50 | `  },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 51 | `  save: (k, v) => store.set(k, v),` | Defines an arrow function, often used as a short callback or reusable operation. |
| 52 | `  today() { const d = new Date(); return d.getFullYear() + '-' + String(d.getMonth() + 1).padStart(2, '0') + '-' + String(d.getDate()).padStart(2, '0'); }` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 53 | `};` | Closes the current function, object, array, callback, or expression. |
| 54 | `` | Blank line used to separate related code sections and improve readability. |
| 55 | `/* ---------------- Page chrome: header, navigation, theme panel, footer ---------------- */` | Comment/documentation for developers; it does not run as application code. |
| 56 | `function renderCollegeDateBanner() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 57 | `  if (document.getElementById('fv-date-banner')) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 58 | `  const banner = document.createElement('div');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 59 | `  banner.id = 'fv-date-banner';` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 60 | `  banner.setAttribute('role', 'status');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 61 | `  banner.style.cssText = 'position:sticky;top:0;z-index:1000;padding:9px 16px;text-align:center;background:#102b46;color:#fff;font-weight:600;letter-spacing:.2px;box-shadow:0 2p...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 62 | `  const update = () => {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 63 | `    const now = new Date();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 64 | `    banner.textContent = new Intl.DateTimeFormat('en-IN', { timeZone:'Asia/Kolkata', weekday:'long', day:'2-digit', month:'long', year:'numeric' }).format(now) + '  ·  ' + new I...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 65 | `  };` | Closes the current function, object, array, callback, or expression. |
| 66 | `  update(); setInterval(update, 1000);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 67 | `  document.body.prepend(banner);` | Reads or updates the browser page, its elements, or browser-provided information. |
| 68 | `}` | Closes the current function, object, array, callback, or expression. |
| 69 | `` | Blank line used to separate related code sections and improve readability. |
| 70 | `function renderChrome() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 71 | `  renderCollegeDateBanner();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 72 | `  const primaryPages = [` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 73 | `    ['index.html', 'Home'], ['about.html', 'About'], ['register.html', 'Register face'],` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 74 | `    ['attendance.html', 'Attendance'], ['records.html', 'Records']` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 75 | `  ];` | Closes the current function, object, array, callback, or expression. |
| 76 | `  // Keep every More destination explicit and grouped. These are real pages in this project.` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 77 | `  const extraGroups = [` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 78 | `    ['Staff dashboards', [` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 79 | `      ['staff-dashboards.html', 'Open staff dashboard centre'],` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 80 | `      ['teacher-login.html', 'Teacher sign in'], ['teacher-dashboard.html', 'Teacher dashboard (signed in)'], ['admin-login.html', 'Admin sign in'], ['admin-dashboard.html', 'Ad...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 81 | `    ]],` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 82 | `    ['Attendance & security', [` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 83 | `      ['attendance-security.html', 'Open attendance & security centre'],` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 84 | `      ['records.html', 'Attendance reports'], ['live-monitoring.html', 'Live attendance'],` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 85 | `      ['gps-monitoring.html', 'GPS monitoring'], ['security-alerts.html', 'Security alerts']` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 86 | `    ]],` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 87 | `    ['Management & help', [` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 88 | `      ['admin.html', 'Local admin settings'], ['lab.html', 'Face vector lab'],` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 89 | `      ['contact.html', 'Help & contact'], ['about.html', 'About FaceVector']` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 90 | `    ]]` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 91 | `  ];` | Closes the current function, object, array, callback, or expression. |
| 92 | `  const here = location.pathname.split('/').pop() \|\| 'index.html';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 93 | `  const nav = $('nav');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 94 | `  if (nav) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 95 | `    nav.innerHTML = '<header><div class="bar"><a class="brand" href="index.html"><i></i><span>FaceVector<small>ATTENDANCE</small></span></a>' +` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 96 | `      '<nav class="page-nav" aria-label="Main navigation">' +` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 97 | `      primaryPages.map(([href, label]) => \`<a href="${href}"${href === here ? ' class="on" aria-current="page"' : ''}>${label}</a>\`).join('') +` | Defines an arrow function, often used as a short callback or reusable operation. |
| 98 | `      '<details class="nav-more"><summary>More</summary><div class="nav-more-menu">' +` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 99 | `      extraGroups.map(([group, items]) => { const hub = group === 'Staff dashboards' ? 'staff-dashboards.html' : group === 'Attendance & security' ? 'attendance-security.html' :...` | Defines an arrow function, often used as a short callback or reusable operation. |
| 100 | `      '</div></details></nav><div class="themewrap" id="themewrap"></div></div></header>';` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 101 | `    // Native details provides click/touch support; these handlers add predictable dismissal.` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 102 | `    const more = nav.querySelector('.nav-more');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 103 | `    if (more) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 104 | `      more.addEventListener('click', event => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 105 | `        if (event.target.closest('.nav-more-menu a')) more.open = false;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 106 | `      });` | Closes the current function, object, array, callback, or expression. |
| 107 | `      document.addEventListener('click', event => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 108 | `        if (!more.contains(event.target)) more.open = false;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 109 | `      });` | Closes the current function, object, array, callback, or expression. |
| 110 | `      document.addEventListener('keydown', event => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 111 | `        if (event.key === 'Escape' && more.open) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 112 | `          more.open = false;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 113 | `          more.querySelector('summary').focus();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 114 | `        }` | Closes the current function, object, array, callback, or expression. |
| 115 | `      });` | Closes the current function, object, array, callback, or expression. |
| 116 | `    }` | Closes the current function, object, array, callback, or expression. |
| 117 | `    buildThemePanel();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 118 | `  }` | Closes the current function, object, array, callback, or expression. |
| 119 | `  const foot = $('foot');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 120 | `  if (foot) foot.innerHTML = '<footer>FaceVector Attendance &middot; browser-only records stay on this device; optional server attendance requires sign-in and consent &middot; <...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 121 | `  if (!$('toast')) { const t = document.createElement('div'); t.id = 'toast'; t.setAttribute('role', 'status'); document.body.appendChild(t); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 122 | `  const s1 = $('s1');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 123 | `  if (s1) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 124 | `    s1.textContent = DB.people().length;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 125 | `    $('s2').textContent = new Set(DB.logs().filter(l => l.date === DB.today()).map(l => l.id)).size;` | Reads or updates the browser page, its elements, or browser-provided information. |
| 126 | `    $('s3').textContent = DB.logs().length;` | Reads or updates the browser page, its elements, or browser-provided information. |
| 127 | `  }` | Closes the current function, object, array, callback, or expression. |
| 128 | `}` | Closes the current function, object, array, callback, or expression. |
| 129 | `` | Blank line used to separate related code sections and improve readability. |
| 130 | `function buildThemePanel() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 131 | `  const wrap = $('themewrap'); if (!wrap \|\| !window.Theme) return;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 132 | `  wrap.innerHTML = \`<button class="themebtn" id="themebtn" aria-expanded="false" aria-controls="themepanel"><i></i>Colours</button>` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 133 | `    <div class="themepanel" id="themepanel" role="dialog" aria-label="Colour settings" hidden>` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 134 | `      <section><h3>Mode</h3><div class="seg" id="modeseg">` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 135 | `        <button data-mode="auto">Auto</button><button data-mode="light">Light</button><button data-mode="dark">Dark</button></div></section>` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 136 | `      <section><h3>Colour scheme</h3><div class="swatches" id="swatches"></div></section>` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 137 | `      <section><h3>Custom colours</h3>` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 138 | `        <div class="row"><label class="colpick">Buttons &amp; links<input type="color" id="customcol" aria-label="Pick a custom accent colour"></label>` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 139 | `        <label class="colpick">Page background<input type="color" id="paperCol" aria-label="Pick a custom page background colour"></label></div>` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 140 | `        <div class="row"><button class="btn alt small" id="paperClear">Background from scheme</button><button class="btn alt small" id="themereset">Reset all</button></div></sec...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 141 | `    </div>\`;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 142 | `  const btn = $('themebtn'), panel = $('themepanel');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 143 | `  $('swatches').innerHTML = Object.entries(Theme.PRESETS).map(([k, p]) =>` | Reads or updates the browser page, its elements, or browser-provided information. |
| 144 | `    \`<button class="swatch" data-preset="${k}" title="${esc(p.name)}" aria-label="${esc(p.name)} colour scheme"></button>\`).join('');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 145 | `  document.querySelectorAll('.swatch').forEach(b => { const p = Theme.PRESETS[b.dataset.preset]; b.style.background = 'linear-gradient(135deg,' + p.accent + ' 50%,' + p.paper + ...` | Reads or updates the browser page, its elements, or browser-provided information. |
| 146 | `` | Blank line used to separate related code sections and improve readability. |
| 147 | `  const sync = () => {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 148 | `    const t = Theme.get();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 149 | `    document.querySelectorAll('#modeseg button').forEach(b => b.setAttribute('aria-pressed', String(b.dataset.mode === t.mode)));` | Reads or updates the browser page, its elements, or browser-provided information. |
| 150 | `    document.querySelectorAll('.swatch').forEach(b => b.setAttribute('aria-pressed', String(b.dataset.preset === t.preset)));` | Reads or updates the browser page, its elements, or browser-provided information. |
| 151 | `    $('customcol').value = t.preset === 'custom' ? t.custom : Theme.PRESETS[t.preset].accent;` | Reads or updates the browser page, its elements, or browser-provided information. |
| 152 | `    $('paperCol').value = t.paper \|\| (t.preset === 'custom' ? '#d6efe3' : Theme.PRESETS[t.preset].paper);` | Reads or updates the browser page, its elements, or browser-provided information. |
| 153 | `  };` | Closes the current function, object, array, callback, or expression. |
| 154 | `  const close = () => { panel.hidden = true; btn.setAttribute('aria-expanded', 'false'); };` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 155 | `  btn.onclick = e => { e.stopPropagation(); panel.hidden = !panel.hidden; btn.setAttribute('aria-expanded', String(!panel.hidden)); };` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 156 | `  panel.onclick = e => e.stopPropagation();` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 157 | `  document.addEventListener('click', close);` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 158 | `  document.addEventListener('keydown', e => { if (e.key === 'Escape' && !panel.hidden) { close(); btn.focus(); } });` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 159 | `  $('modeseg').onclick = e => { const b = e.target.closest('button'); if (b) Theme.set({ mode: b.dataset.mode }); };` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 160 | `  $('swatches').onclick = e => { const b = e.target.closest('button'); if (b) Theme.set({ preset: b.dataset.preset }); };` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 161 | `  $('customcol').oninput = e => Theme.set({ custom: e.target.value });` | Reads or updates the browser page, its elements, or browser-provided information. |
| 162 | `  $('paperCol').oninput = e => Theme.set({ paper: e.target.value });` | Reads or updates the browser page, its elements, or browser-provided information. |
| 163 | `  $('paperClear').onclick = () => Theme.set({ paper: '' });` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 164 | `  $('themereset').onclick = () => Theme.reset();` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 165 | `  window.addEventListener('themechange', sync);` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 166 | `  sync();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 167 | `}` | Closes the current function, object, array, callback, or expression. |
| 168 | `` | Blank line used to separate related code sections and improve readability. |
| 169 | `let toastTimer;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 170 | `function toast(msg) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 171 | `  const t = $('toast'); if (!t) return;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 172 | `  t.textContent = msg; t.classList.add('show');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 173 | `  clearTimeout(toastTimer); toastTimer = setTimeout(() => t.classList.remove('show'), 2800);` | Defines an arrow function, often used as a short callback or reusable operation. |
| 174 | `}` | Closes the current function, object, array, callback, or expression. |
| 175 | `` | Blank line used to separate related code sections and improve readability. |
| 176 | `function setStatus(el, msg, type = '') { if (el) { el.textContent = msg; el.className = 'status ' + type; } }` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 177 | `` | Blank line used to separate related code sections and improve readability. |
| 178 | `function beep() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 179 | `  try {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 180 | `    const a = new (window.AudioContext \|\| window.webkitAudioContext)(), o = a.createOscillator();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 181 | `    o.frequency.value = 880; o.connect(a.destination); o.start();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 182 | `    setTimeout(() => { o.stop(); a.close(); }, 130);` | Defines an arrow function, often used as a short callback or reusable operation. |
| 183 | `  } catch (e) { /* sound is optional */ }` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 184 | `}` | Closes the current function, object, array, callback, or expression. |
| 185 | `` | Blank line used to separate related code sections and improve readability. |
| 186 | `function download(filename, text, type) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 187 | `  const a = document.createElement('a');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 188 | `  a.href = URL.createObjectURL(new Blob([text], { type }));` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 189 | `  a.download = filename; a.click();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 190 | `  setTimeout(() => URL.revokeObjectURL(a.href), 1000);` | Defines an arrow function, often used as a short callback or reusable operation. |
| 191 | `}` | Closes the current function, object, array, callback, or expression. |
| 192 | `` | Blank line used to separate related code sections and improve readability. |
| 193 | `// quotes the value and blocks spreadsheet formula injection (= + - @ at the start of a cell)` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 194 | `const csvCell = v => { let s = String(v ?? ''); if (/^[=+\-@\t\r]/.test(s)) s = "'" + s; return '"' + s.replace(/"/g, '""') + '"'; };` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 195 | `` | Blank line used to separate related code sections and improve readability. |
| 196 | `document.addEventListener('DOMContentLoaded', renderChrome);` | Connects a user interaction (such as a click or change) to the function that handles it. |

## `js/records.js`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `/* Server-backed attendance records and CSV export. */` | Comment/documentation for developers; it does not run as application code. |
| 2 | `'use strict';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 3 | `document.addEventListener('DOMContentLoaded', () => loadServerRecords().catch(error => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 4 | `  const target = $('logs'); if (target) target.innerHTML = \`<tr><td colspan="5">${esc(error.message \|\| 'Could not load attendance records.')}</td></tr>\`;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 5 | `}));` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 6 | `` | Blank line used to separate related code sections and improve readability. |
| 7 | `let serverRecords = [];` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 8 | `let serverStudents = [];` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 9 | `async function loadServerRecords() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 10 | `  if (!await requireRole(['admin', 'teacher'])) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 11 | `  const [records, students] = await Promise.all([api('/attendance'), api('/students')]);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 12 | `  serverRecords = records;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 13 | `  serverStudents = students;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 14 | `  const sessions = [...new Set(records.map(row => \`${row.session?.className \|\| ''}${row.session?.label ? \` · ${row.session.label}\` : ''}\`.trim()).filter(Boolean))].sort();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 15 | `  $('fsession').innerHTML = '<option value="">All sessions</option>' + sessions.map(value => \`<option value="${esc(value)}">${esc(value)}</option>\`).join('');` | Reads or updates the browser page, its elements, or browser-provided information. |
| 16 | `  $('fdate').value = appTodayKolkata();` | Reads or updates the browser page, its elements, or browser-provided information. |
| 17 | `  ['fdate', 'fsearch', 'fsession'].forEach(id => $(id).addEventListener('input', renderServerRecords));` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 18 | `  $('fclear').onclick = () => { $('fdate').value = ''; $('fsearch').value = ''; $('fsession').value = ''; renderServerRecords(); };` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 19 | `  $('csv').onclick = exportServerRecords;` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 20 | `  renderServerRecords();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 21 | `  connectSocket(row => {` | Defines an arrow function, often used as a short callback or reusable operation. |
| 22 | `    if (row?._id && !serverRecords.some(item => String(item._id) === String(row._id))) serverRecords.unshift(row);` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 23 | `    renderServerRecords();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 24 | `  });` | Closes the current function, object, array, callback, or expression. |
| 25 | `}` | Closes the current function, object, array, callback, or expression. |
| 26 | `function selectedServerRecords() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 27 | `  const date = $('fdate').value, session = $('fsession').value, query = $('fsearch').value.trim().toLowerCase();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 28 | `  return serverRecords.filter(row => {` | Returns a result or changes the current program flow. |
| 29 | `    const label = \`${row.session?.className \|\| ''}${row.session?.label ? \` · ${row.session.label}\` : ''}\`.trim();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 30 | `    const person = \`${row.student?.name \|\| ''} ${row.student?.roll \|\| ''}\`.toLowerCase();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 31 | `    return (!date \|\| row.date === date) && (!session \|\| label === session) && (!query \|\| person.includes(query));` | Returns a result or changes the current program flow. |
| 32 | `  });` | Closes the current function, object, array, callback, or expression. |
| 33 | `}` | Closes the current function, object, array, callback, or expression. |
| 34 | `function renderServerRecords() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 35 | `  const rows = selectedServerRecords();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 36 | `  $('logs').innerHTML = rows.length ? rows.map(row => \`<tr><td>${esc(row.student?.name \|\| 'Student')}</td><td>${esc(row.student?.roll \|\| '')}</td><td>${esc(row.session?.cla...` | Reads or updates the browser page, its elements, or browser-provided information. |
| 37 | `  const session = $('fsession').value;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 38 | `  const eligible = serverRecords.filter(row => !session \|\| \`${row.session?.className \|\| ''}${row.session?.label ? \` · ${row.session.label}\` : ''}\`.trim() === session);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 39 | `  const dayCount = new Set(eligible.map(row => row.date)).size;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 40 | `  $('summary').innerHTML = serverStudents.length ? serverStudents.map(student => {` | Reads or updates the browser page, its elements, or browser-provided information. |
| 41 | `    const present = new Set(eligible.filter(row => String(row.student?._id) === String(student._id)).map(row => row.date)).size;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 42 | `    const pct = dayCount ? Math.min(100, Math.round(present / dayCount * 100)) : 0;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 43 | `    return \`<tr><td>${esc(student.name)}</td><td>${esc(student.roll)}</td><td>${present} / ${dayCount}</td><td><div class="meter ${pct < 75 ? 'low' : ''}"><i data-w="${pct}"></...` | Returns a result or changes the current program flow. |
| 44 | `  }).join('') : '<tr><td colspan="5">No active students.</td></tr>';` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 45 | `  document.querySelectorAll('#summary [data-w]').forEach(node => { node.style.width = \`${node.dataset.w}%\`; });` | Reads or updates the browser page, its elements, or browser-provided information. |
| 46 | `  $('k1').textContent = serverRecords.length;` | Reads or updates the browser page, its elements, or browser-provided information. |
| 47 | `  $('k2').textContent = new Set(serverRecords.map(row => row.date)).size;` | Reads or updates the browser page, its elements, or browser-provided information. |
| 48 | `  $('k3').textContent = serverStudents.length;` | Reads or updates the browser page, its elements, or browser-provided information. |
| 49 | `  $('k4').textContent = new Set(serverRecords.filter(row => row.date === appTodayKolkata()).map(row => String(row.student?._id))).size;` | Reads or updates the browser page, its elements, or browser-provided information. |
| 50 | `}` | Closes the current function, object, array, callback, or expression. |
| 51 | `function exportServerRecords() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 52 | `  const quote = value => \`"${String(value ?? '').replace(/"/g, '""')}"\`;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 53 | `  const head = ['Name', 'Roll', 'Class', 'Session', 'Date', 'Time', 'Verification'];` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 54 | `  const rows = selectedServerRecords().map(row => [row.student?.name, row.student?.roll, row.session?.className, row.session?.label, row.date, row.checkIn ? new Date(row.checkIn...` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 55 | `  download(\`facevector-attendance-${appTodayKolkata()}.csv\`, '\ufeff' + [head, ...rows].map(row => row.map(quote).join(',')).join('\r\n'), 'text/csv;charset=utf-8');` | Defines an arrow function, often used as a short callback or reusable operation. |
| 56 | `}` | Closes the current function, object, array, callback, or expression. |

## `js/register.js`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `/* Register face page: capture 5 samples, check quality, save name + embeddings. */` | Comment/documentation for developers; it does not run as application code. |
| 2 | `(function () {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 3 | `  const NEEDED = 5;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 4 | `  const video = $('video'), overlay = $('overlay');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 5 | `  let samples = [], live = null, running = false, ready = false;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 6 | `` | Blank line used to separate related code sections and improve readability. |
| 7 | `  const say = (m, t) => setStatus($('status'), m, t);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 8 | `` | Blank line used to separate related code sections and improve readability. |
| 9 | `  function refresh() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 10 | `    $('count').textContent = samples.length;` | Reads or updates the browser page, its elements, or browser-provided information. |
| 11 | `    $('bar').firstElementChild.style.width = (samples.length / NEEDED * 100) + '%';` | Reads or updates the browser page, its elements, or browser-provided information. |
| 12 | `    $('save').disabled = samples.length < NEEDED;` | Reads or updates the browser page, its elements, or browser-provided information. |
| 13 | `    $('cap').disabled = !running \|\| !ready \|\| samples.length >= NEEDED;` | Reads or updates the browser page, its elements, or browser-provided information. |
| 14 | `    $('flip').disabled = !running;` | Reads or updates the browser page, its elements, or browser-provided information. |
| 15 | `  }` | Closes the current function, object, array, callback, or expression. |
| 16 | `` | Blank line used to separate related code sections and improve readability. |
| 17 | `  function recent() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 18 | `    const ps = DB.people().slice(-5).reverse();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 19 | `    $('recent').innerHTML = ps.length` | Reads or updates the browser page, its elements, or browser-provided information. |
| 20 | `      ? ps.map(p => \`<tr><td>${esc(p.name)}</td><td>${esc(p.roll)}</td><td>${esc(p.cls \|\| '-')}</td></tr>\`).join('')` | Defines an arrow function, often used as a short callback or reusable operation. |
| 21 | `      : '<tr><td colspan="3">No one registered yet.</td></tr>';` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 22 | `  }` | Closes the current function, object, array, callback, or expression. |
| 23 | `` | Blank line used to separate related code sections and improve readability. |
| 24 | `  async function loop() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 25 | `    if (!running) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 26 | `    let r = null;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 27 | `    try { r = await getEmbedding(video); } catch (e) { /* skip frame */ }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 28 | `    const x = overlay.getContext('2d');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 29 | `    overlay.width = video.videoWidth \|\| 640; overlay.height = video.videoHeight \|\| 480;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 30 | `    x.clearRect(0, 0, overlay.width, overlay.height);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 31 | `    const q = $('quality');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 32 | `    if (r) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 33 | `      const qual = faceQuality(r, video);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 34 | `      live = { r, q: qual };` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 35 | `      x.lineWidth = 4; x.strokeStyle = qual.ok ? '#14866d' : '#d99a2b';` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 36 | `      x.strokeRect(r.box.x, r.box.y, r.box.width, r.box.height);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 37 | `      q.textContent = qual.msg; q.className = 'badge ' + (qual.ok ? 'ok' : 'warn');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 38 | `    } else {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 39 | `      live = null; q.textContent = 'No face found'; q.className = 'badge bad';` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 40 | `    }` | Closes the current function, object, array, callback, or expression. |
| 41 | `    if (running) setTimeout(loop, 450);` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 42 | `  }` | Closes the current function, object, array, callback, or expression. |
| 43 | `` | Blank line used to separate related code sections and improve readability. |
| 44 | `  function stopAll() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 45 | `    running = false; stopCamera(video);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 46 | `    overlay.getContext('2d').clearRect(0, 0, overlay.width, overlay.height);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 47 | `    $('start').textContent = 'Start camera';` | Reads or updates the browser page, its elements, or browser-provided information. |
| 48 | `    $('quality').textContent = 'Camera off'; $('quality').className = 'badge';` | Reads or updates the browser page, its elements, or browser-provided information. |
| 49 | `    refresh();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 50 | `  }` | Closes the current function, object, array, callback, or expression. |
| 51 | `` | Blank line used to separate related code sections and improve readability. |
| 52 | `  loadModels().then(() => { ready = true; say('Models ready. Start the camera.'); refresh(); })` | Defines an arrow function, often used as a short callback or reusable operation. |
| 53 | `    .catch(() => say('Could not load the face models. Check your internet connection and reload.', 'bad'));` | Defines an arrow function, often used as a short callback or reusable operation. |
| 54 | `` | Blank line used to separate related code sections and improve readability. |
| 55 | `  $('start').onclick = async () => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 56 | `    if (running) return stopAll();` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 57 | `    if (!ready) return say('Models are still loading...');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 58 | `    try { await startCamera(video); } catch (e) { return say(cameraError(e), 'bad'); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 59 | `    running = true; $('start').textContent = 'Stop camera';` | Reads or updates the browser page, its elements, or browser-provided information. |
| 60 | `    say('Camera on. Look at the camera and press Capture.', 'ok'); refresh(); loop();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 61 | `  };` | Closes the current function, object, array, callback, or expression. |
| 62 | `` | Blank line used to separate related code sections and improve readability. |
| 63 | `  document.addEventListener('camerastopped', () => { if (running) { stopAll(); say('Camera stopped.'); } });` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 64 | `` | Blank line used to separate related code sections and improve readability. |
| 65 | `  $('flip').onclick = async () => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 66 | `    try { await flipCamera(video); } catch (e) { say(cameraError(e), 'bad'); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 67 | `  };` | Closes the current function, object, array, callback, or expression. |
| 68 | `` | Blank line used to separate related code sections and improve readability. |
| 69 | `  $('cap').onclick = () => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 70 | `    if (!live) return say('No face found. Face the camera.', 'bad');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 71 | `    if (!live.q.ok) return say(live.q.msg, 'bad');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 72 | `    const e = live.r.embedding;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 73 | `    if (samples.length && euclidean(e, samples[0]) > 0.6) return say('This looks like a different face. Only one person at a time.', 'bad');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 74 | `    samples.push(e);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 75 | `    say(samples.length < NEEDED ? \`Sample ${samples.length} of ${NEEDED} captured. Turn your head slightly.\` : 'All samples captured. Press Save person.', 'ok');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 76 | `    refresh();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 77 | `  };` | Closes the current function, object, array, callback, or expression. |
| 78 | `` | Blank line used to separate related code sections and improve readability. |
| 79 | `  $('reset').onclick = () => { samples = []; say('Samples cleared.'); refresh(); };` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 80 | `` | Blank line used to separate related code sections and improve readability. |
| 81 | `  $('save').onclick = async () => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 82 | `    // Read and validate every identity field at the moment Save is pressed.` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 83 | `    const nameInput = $('name'), rollInput = $('roll'), classInput = $('cls');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 84 | `    const n = Check.name(nameInput.value);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 85 | `    const rl = Check.roll(rollInput.value);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 86 | `    const cl = Check.cls(classInput.value);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 87 | `    if (!n) { nameInput.focus(); return toast('Enter the person’s full name.'); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 88 | `    if (!rl) { rollInput.focus(); return toast('Enter a valid Roll / ID (letters, numbers, - . / only; max 30).'); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 89 | `    if (!cl) { classInput.focus(); return toast('Enter the person’s class.'); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 90 | `    if (samples.length < NEEDED) return toast('Capture all ' + NEEDED + ' face samples first.');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 91 | `    const people = DB.people();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 92 | `    if (people.some(p => String(p.roll).toLowerCase() === rl.toLowerCase())) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 93 | `      rollInput.focus(); return toast('This Roll / ID already exists. Use a unique number.');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 94 | `    }` | Closes the current function, object, array, callback, or expression. |
| 95 | `    const dup = rankPeople(samples[0])[0];` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 96 | `    if (dup && dup.distance < DB.settings().threshold &&` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 97 | `        !confirm('This face looks like ' + dup.person.name + '. Register as a new person anyway?')) return;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 98 | `` | Blank line used to separate related code sections and improve readability. |
| 99 | `    const newPerson = {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 100 | `      id: Date.now(), name: n, roll: rl, cls: cl,` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 101 | `      embeddings: samples.map(vector => Array.from(vector)),` | Defines an arrow function, often used as a short callback or reusable operation. |
| 102 | `      created: new Date().toISOString()` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 103 | `    };` | Closes the current function, object, array, callback, or expression. |
| 104 | `    const updatedPeople = people.concat(newPerson);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 105 | `    if (!DB.save('people', updatedPeople)) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 106 | `` | Blank line used to separate related code sections and improve readability. |
| 107 | `    // Verify persistence before clearing the form or reporting success.` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 108 | `    const savedPerson = DB.people().find(p => p.id === newPerson.id);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 109 | `    if (!savedPerson \|\| savedPerson.name !== n \|\| savedPerson.roll !== rl \|\| savedPerson.cls !== cl) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 110 | `      return toast('Could not verify the saved name and class. Please check browser storage and try again.');` | Returns a result or changes the current program flow. |
| 111 | `    }` | Closes the current function, object, array, callback, or expression. |
| 112 | `    let serverMessage = '';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 113 | `    if ($('serverTemplateConsent')?.checked && typeof token !== 'undefined' && token && typeof api === 'function') {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 114 | `      try {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 115 | `        const account = (await api('/me')).user;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 116 | `        if (['admin', 'teacher'].includes(account.role)) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 117 | `          const matches = await api('/students?roll=' + encodeURIComponent(rl));` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 118 | `          const student = matches.find(row => String(row.roll).toLowerCase() === rl.toLowerCase());` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 119 | `          if (student) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 120 | `            await api('/students/' + encodeURIComponent(student._id) + '/face-templates', { method: 'POST', body: JSON.stringify({ templates: samples }) });` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 121 | `            serverMessage = ' Face vectors were synced to the server roster.';` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 122 | `          } else serverMessage = ' No matching assigned server roster entry was found; data stayed in this browser.';` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 123 | `        }` | Closes the current function, object, array, callback, or expression. |
| 124 | `      } catch (error) { serverMessage = ' Local registration succeeded, but server sync failed: ' + error.message; }` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 125 | `    } else if ($('serverTemplateConsent')?.checked) serverMessage = ' Sign in with an authorized Teacher or Admin account to sync to the server.';` | Reads or updates the browser page, its elements, or browser-provided information. |
| 126 | `    toast(n + ' (' + cl + ') registered successfully.' + serverMessage);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 127 | `    samples = []; nameInput.value = rollInput.value = classInput.value = '';` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 128 | `    if ($('serverTemplateConsent')) $('serverTemplateConsent').checked = false;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 129 | `    say('Saved locally. You can register the next person.', 'ok'); refresh(); recent();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 130 | `  };` | Closes the current function, object, array, callback, or expression. |
| 131 | `` | Blank line used to separate related code sections and improve readability. |
| 132 | `  refresh(); recent();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 133 | `})();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |

## `js/theme.js`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `/* Dynamic colour system.` | Comment/documentation for developers; it does not run as application code. |
| 2 | `   - Mode: Auto (follows the phone / laptop setting live), Light or Dark` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 3 | `   - Preset colour schemes + a custom accent colour picker` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 4 | `   - Every page colour is recalculated from the accent, with contrast kept readable` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 5 | `   - Choice is remembered in this browser and shared between open tabs` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 6 | `   Loaded in <head> so the right colours are painted from the first frame (no flash). */` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 7 | `(function () {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 8 | `  'use strict';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 9 | `  const KEY = 'fv-theme';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 10 | `  const PRESETS = {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 11 | `    sea:    { name: 'Sea',    accent: '#2f54d6', paper: '#a8e0c9' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 12 | `    ocean:  { name: 'Ocean',  accent: '#0b6fb8', paper: '#b9dcf3' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 13 | `    sunset: { name: 'Sunset', accent: '#c2410c', paper: '#f8d4b4' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 14 | `    violet: { name: 'Violet', accent: '#6d3fd1', paper: '#d9ccf5' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 15 | `    rose:   { name: 'Rose',   accent: '#c0245f', paper: '#f6c9da' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 16 | `    forest: { name: 'Forest', accent: '#1f7a3d', paper: '#c4e6c3' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 17 | `    slate:  { name: 'Slate',  accent: '#374a6b', paper: '#d3d9e3' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 18 | `    teal:   { name: 'Teal',   accent: '#0f766e', paper: '#b7e4df' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 19 | `    indigo: { name: 'Indigo', accent: '#4338ca', paper: '#cfd0f5' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 20 | `    crimson:{ name: 'Crimson',accent: '#b91c1c', paper: '#f6c4c4' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 21 | `    gold:   { name: 'Gold',   accent: '#a16207', paper: '#f5e3a6' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 22 | `    lime:   { name: 'Lime',   accent: '#4d7c0f', paper: '#d9edb0' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 23 | `    pink:   { name: 'Pink',   accent: '#be185d', paper: '#fbcfe8' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 24 | `    sky:    { name: 'Sky',    accent: '#0369a1', paper: '#c8e6fa' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 25 | `    brown:  { name: 'Coffee', accent: '#7c4a21', paper: '#e8d3bd' },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 26 | `    mono:   { name: 'Mono',   accent: '#1f2937', paper: '#e5e7eb' }` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 27 | `  };` | Closes the current function, object, array, callback, or expression. |
| 28 | `  const HEX = /^#[0-9a-f]{6}$/i;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 29 | `  const root = document.documentElement;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 30 | `  const mq = window.matchMedia ? window.matchMedia('(prefers-color-scheme: dark)') : null;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 31 | `` | Blank line used to separate related code sections and improve readability. |
| 32 | `  /* ---------- colour maths ---------- */` | Comment/documentation for developers; it does not run as application code. |
| 33 | `  const toRgb = h => [1, 3, 5].map(i => parseInt(h.slice(i, i + 2), 16));` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 34 | `  const toHex = c => '#' + c.map(v => Math.max(0, Math.min(255, Math.round(v))).toString(16).padStart(2, '0')).join('');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 35 | `  const mix = (a, b, t) => { const x = toRgb(a), y = toRgb(b); return toHex(x.map((v, i) => v * t + y[i] * (1 - t))); }; // t = share of a` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 36 | `  function toHsl(h) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 37 | `    const [r, g, b] = toRgb(h).map(v => v / 255), mx = Math.max(r, g, b), mn = Math.min(r, g, b), l = (mx + mn) / 2, d = mx - mn;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 38 | `    let hh = 0, s = 0;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 39 | `    if (d) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 40 | `      s = d / (1 - Math.abs(2 * l - 1));` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 41 | `      hh = mx === r ? ((g - b) / d) % 6 : mx === g ? (b - r) / d + 2 : (r - g) / d + 4;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 42 | `      hh *= 60; if (hh < 0) hh += 360;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 43 | `    }` | Closes the current function, object, array, callback, or expression. |
| 44 | `    return [hh, s, l];` | Returns a result or changes the current program flow. |
| 45 | `  }` | Closes the current function, object, array, callback, or expression. |
| 46 | `  function fromHsl(h, s, l) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 47 | `    const c = (1 - Math.abs(2 * l - 1)) * s, x = c * (1 - Math.abs((h / 60) % 2 - 1)), m = l - c / 2;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 48 | `    const [r, g, b] = h < 60 ? [c, x, 0] : h < 120 ? [x, c, 0] : h < 180 ? [0, c, x] : h < 240 ? [0, x, c] : h < 300 ? [x, 0, c] : [c, 0, x];` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 49 | `    return toHex([(r + m) * 255, (g + m) * 255, (b + m) * 255]);` | Returns a result or changes the current program flow. |
| 50 | `  }` | Closes the current function, object, array, callback, or expression. |
| 51 | `  const lum = h => { const [r, g, b] = toRgb(h).map(v => { v /= 255; return v <= 0.03928 ? v / 12.92 : Math.pow((v + 0.055) / 1.055, 2.4); }); return 0.2126 * r + 0.7152 * g + 0...` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 52 | `  const clampL = (h, lo, hi) => { const [a, s, l] = toHsl(h); return fromHsl(a, s, Math.max(lo, Math.min(hi, l))); };` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 53 | `` | Blank line used to separate related code sections and improve readability. |
| 54 | `  /* ---------- palette: every variable used by style.css ---------- */` | Comment/documentation for developers; it does not run as application code. |
| 55 | `  function palette(mode, accent0, paper0, customPaper) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 56 | `    const dark = mode === 'dark';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 57 | `    const accent = dark ? clampL(accent0, 0.68, 0.84) : clampL(accent0, 0.12, 0.44);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 58 | `    const card = dark ? mix(accent, '#141a2e', 0.06) : mix(accent, '#ffffff', 0.025);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 59 | `    const paper = dark ? (customPaper ? mix(customPaper, '#0b1020', 0.2) : mix(accent0, '#0b1020', 0.15)) : paper0;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 60 | `    const ink = dark ? '#e8ecf8' : '#16213e';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 61 | `    return {` | Returns a result or changes the current program flow. |
| 62 | `      '--paper': paper, '--card': card, '--ink': ink,` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 63 | `      '--muted': dark ? '#aab5d3' : '#3b4660',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 64 | `      '--line': dark ? mix(accent, card, 0.2) : mix(accent0, card, 0.2),` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 65 | `      '--accent': accent,` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 66 | `      '--on-accent': lum(accent) > 0.4 ? '#0b1020' : '#ffffff',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 67 | `      '--accent-soft': mix(accent, card, dark ? 0.2 : 0.13),` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 68 | `      '--field': dark ? mix(accent, '#0e1324', 0.05) : '#ffffff',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 69 | `      '--code-bg': mix(accent, card, dark ? 0.1 : 0.07),` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 70 | `      '--hover': mix(accent, card, 0.06),` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 71 | `      '--ok': dark ? '#4cc9a8' : '#14866d', '--ok-soft': dark ? mix('#4cc9a8', card, 0.16) : '#dcf3ec',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 72 | `      '--bad': dark ? '#ff8a73' : '#c8432b', '--bad-soft': dark ? mix('#ff8a73', card, 0.16) : '#fbe5e0',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 73 | `      '--warn': dark ? '#e6b450' : '#9a6a14', '--warn-soft': dark ? mix('#e6b450', card, 0.16) : '#fdf0d5',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 74 | `      '--warn-line': '#d99a2b',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 75 | `      '--shadow': dark ? '0 8px 28px rgba(0,0,0,.5)' : '0 6px 24px rgba(10,20,50,.12)'` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 76 | `    };` | Closes the current function, object, array, callback, or expression. |
| 77 | `  }` | Closes the current function, object, array, callback, or expression. |
| 78 | `` | Blank line used to separate related code sections and improve readability. |
| 79 | `  /* ---------- state ---------- */` | Comment/documentation for developers; it does not run as application code. |
| 80 | `  function load() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 81 | `    let s = {};` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 82 | `    try { s = JSON.parse(localStorage.getItem(KEY)) \|\| {}; } catch (e) { s = {}; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 83 | `    return {` | Returns a result or changes the current program flow. |
| 84 | `      mode: ['auto', 'light', 'dark'].includes(s.mode) ? s.mode : 'auto',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 85 | `      preset: PRESETS[s.preset] \|\| s.preset === 'custom' ? s.preset : 'sea',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 86 | `      custom: HEX.test(s.custom \|\| '') ? s.custom : '#2f54d6',` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 87 | `      paper: HEX.test(s.paper \|\| '') ? s.paper : ''   // custom page background ('' = from colour scheme)` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 88 | `    };` | Closes the current function, object, array, callback, or expression. |
| 89 | `  }` | Closes the current function, object, array, callback, or expression. |
| 90 | `  let state = load();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 91 | `  const resolve = () => state.mode === 'auto' ? (mq && mq.matches ? 'dark' : 'light') : state.mode;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 92 | `` | Blank line used to separate related code sections and improve readability. |
| 93 | `  function apply() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 94 | `    const mode = resolve();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 95 | `    const base = state.preset === 'custom' ? { accent: state.custom, paper: mix(state.custom, '#ffffff', 0.24) } : PRESETS[state.preset];` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 96 | `    const p = palette(mode, base.accent, state.paper \|\| base.paper, state.paper);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 97 | `    for (const k in p) root.style.setProperty(k, p[k]);` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 98 | `    root.style.colorScheme = mode;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 99 | `    root.setAttribute('data-theme', mode);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 100 | `    let meta = document.querySelector('meta[name="theme-color"]');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 101 | `    if (!meta) { meta = document.createElement('meta'); meta.name = 'theme-color'; document.head.appendChild(meta); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 102 | `    meta.content = p['--card'];` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 103 | `    window.dispatchEvent(new CustomEvent('themechange', { detail: { mode, state } }));` | Reads or updates the browser page, its elements, or browser-provided information. |
| 104 | `  }` | Closes the current function, object, array, callback, or expression. |
| 105 | `  function save() { try { localStorage.setItem(KEY, JSON.stringify(state)); } catch (e) { /* storage blocked: theme still works for this visit */ } }` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 106 | `` | Blank line used to separate related code sections and improve readability. |
| 107 | `  const Theme = {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 108 | `    PRESETS,` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 109 | `    get: () => ({ ...state, resolved: resolve() }),` | Defines an arrow function, often used as a short callback or reusable operation. |
| 110 | `    set(part) {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 111 | `      if (part.mode && ['auto', 'light', 'dark'].includes(part.mode)) state.mode = part.mode;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 112 | `      if (part.preset && (PRESETS[part.preset] \|\| part.preset === 'custom')) { state.preset = part.preset; if (PRESETS[part.preset] && part.paper === undefined) state.paper = ...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 113 | `      if (part.custom && HEX.test(part.custom)) { state.custom = part.custom; state.preset = 'custom'; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 114 | `      if (part.paper === '' \|\| (part.paper && HEX.test(part.paper))) state.paper = part.paper;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 115 | `      save(); apply();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 116 | `    },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 117 | `    reset() { state = { mode: 'auto', preset: 'sea', custom: '#2f54d6', paper: '' }; save(); apply(); },` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 118 | `    /* read the live colour of a CSS variable (used by the canvas map) */` | Comment/documentation for developers; it does not run as application code. |
| 119 | `    css: name => getComputedStyle(root).getPropertyValue(name).trim()` | Defines an arrow function, often used as a short callback or reusable operation. |
| 120 | `  };` | Closes the current function, object, array, callback, or expression. |
| 121 | `  window.Theme = Theme;` | Reads or updates the browser page, its elements, or browser-provided information. |
| 122 | `` | Blank line used to separate related code sections and improve readability. |
| 123 | `  apply();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 124 | `  if (mq) (mq.addEventListener ? mq.addEventListener('change', () => { if (state.mode === 'auto') apply(); }) : mq.addListener(() => { if (state.mode === 'auto') apply(); }));` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 125 | `  window.addEventListener('storage', e => { if (e.key === KEY) { state = load(); apply(); } });` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 126 | `})();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |

## `lab.html`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `<!DOCTYPE html>` | Declares the document as modern HTML5 so the browser uses standards mode. |
| 2 | `<html lang="en">` | Starts the HTML document and identifies its language. |
| 3 | `<head>` | Starts document metadata, page title, and linked resources. |
| 4 | `<meta charset="utf-8">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 5 | `<meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'self' https://cdn.jsdelivr.net; style-src 'self' https://fonts.googleapis.com; font-src https...` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 6 | `<meta name="referrer" content="no-referrer">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 7 | `<meta name="color-scheme" content="light dark">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 8 | `<meta name="theme-color" content="#ffffff">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 9 | `<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 10 | `<title>2D Lab \| FaceVector Attendance</title>` | Sets the page title shown in the browser tab. |
| 11 | `<link rel="preconnect" href="https://fonts.googleapis.com"><link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>` | Loads an external font, stylesheet, icon, or related browser resource. |
| 12 | `<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&display=swap" rel="stylesheet">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 13 | `<link rel="stylesheet" href="css/style.css">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 14 | `<link rel="stylesheet" href="css/assistant.css">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 15 | `<script src="js/theme.js"></script>` | Loads or starts JavaScript that powers page behaviour. |
| 16 | `<link rel="stylesheet" href="css/professional.css">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 17 | `</head>` | Ends the metadata/resource section. |
| 18 | `<body>` | Starts the visible page content. |
| 19 | `<div id="nav"></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 20 | `<main>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 21 | `<h1>2D Lab: face vectors on a map</h1>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 22 | `<p class="lead">Each dot is one saved face sample. The 128-D vectors are squashed to 2D with PCA, so samples of the same person should sit close together. <span id="stats" class...` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 23 | `<canvas id="map" width="900" height="520" aria-label="2D map of face embeddings"></canvas>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 24 | `<div class="muted mt8" id="hover">Hover or tap a dot to see whose face sample it is.</div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 25 | `<div class="chips" id="legend"></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 26 | `` | Blank line used to separate related code sections and improve readability. |
| 27 | `<h2 class="mt26">Test a live face</h2>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 28 | `<div class="grid">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 29 | `  <div class="card">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 30 | `    <div class="cam"><video id="video" playsinline muted></video><div class="ph">Camera is off</div></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 31 | `    <div class="row"><button class="btn alt" id="start">Start camera</button><button class="btn alt" id="flip" disabled>Switch camera</button><select id="camsel" class="camsel" ...` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 32 | `    <div class="status" id="status" role="status">Loading face models...</div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 33 | `  </div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 34 | `  <div class="card">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 35 | `    <h3>Your face vector (first 8 of 128 numbers)</h3>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 36 | `    <p class="mono" id="vec">Press "Plot my face".</p>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 37 | `    <h3>Closest people</h3>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 38 | `    <div class="scroll"><table><thead><tr><th>Name</th><th>Euclidean</th><th>Cosine</th><th>Result</th></tr></thead><tbody id="ranks"><tr><td colspan="4">Nothing plotted yet.</t...` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 39 | `    <p class="muted mt8 fs9">The star on the map is your face. Euclidean distance below the threshold means a match.</p>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 40 | `  </div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 41 | `</div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 42 | `</main>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 43 | `<div id="foot"></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 44 | `<script src="js/main.js"></script>` | Loads or starts JavaScript that powers page behaviour. |
| 45 | `<script src="https://cdn.jsdelivr.net/npm/@vladmandic/face-api@1.7.13/dist/face-api.js" crossorigin="anonymous"></script>` | Loads or starts JavaScript that powers page behaviour. |
| 46 | `<script src="js/face.js"></script><script src="js/lab.js"></script><script src="js/assistant-core.js"></script><script src="js/assistant.js"></script>` | Loads or starts JavaScript that powers page behaviour. |
| 47 | `</body></html>` | Ends the visible page content. |

## `lib/attendance-core.js`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `'use strict';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 2 | `` | Blank line used to separate related code sections and improve readability. |
| 3 | `const EARTH_RADIUS_M = 6371008.8;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 4 | `` | Blank line used to separate related code sections and improve readability. |
| 5 | `function isEmbedding(value) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 6 | `  return Array.isArray(value) && value.length === 128 && value.every(n => Number.isFinite(n) && Math.abs(n) < 10);` | Returns a result or changes the current program flow. |
| 7 | `}` | Closes the current function, object, array, callback, or expression. |
| 8 | `` | Blank line used to separate related code sections and improve readability. |
| 9 | `function euclidean(a, b) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 10 | `  if (!isEmbedding(a) \|\| !isEmbedding(b)) return Infinity;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 11 | `  let sum = 0;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 12 | `  for (let i = 0; i < 128; i++) sum += (a[i] - b[i]) ** 2;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 13 | `  return Math.sqrt(sum);` | Returns a result or changes the current program flow. |
| 14 | `}` | Closes the current function, object, array, callback, or expression. |
| 15 | `` | Blank line used to separate related code sections and improve readability. |
| 16 | `function rankEmbedding(embedding, students) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 17 | `  if (!isEmbedding(embedding)) return [];` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 18 | `  return students.map(student => {` | Returns a result or changes the current program flow. |
| 19 | `    let distance = Infinity;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 20 | `    for (const template of student.faceTemplates \|\| []) distance = Math.min(distance, euclidean(embedding, template));` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 21 | `    return { student, distance };` | Returns a result or changes the current program flow. |
| 22 | `  }).filter(item => Number.isFinite(item.distance)).sort((a, b) => a.distance - b.distance);` | Defines an arrow function, often used as a short callback or reusable operation. |
| 23 | `}` | Closes the current function, object, array, callback, or expression. |
| 24 | `` | Blank line used to separate related code sections and improve readability. |
| 25 | `function matchEmbedding(embedding, students, threshold = 0.5, margin = 0.06) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 26 | `  const ranked = rankEmbedding(embedding, students);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 27 | `  if (!ranked.length) return { status: 'unknown', best: null, second: null };` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 28 | `  const [best, second] = ranked;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 29 | `  if (best.distance >= threshold) return { status: 'unknown', best, second: second \|\| null };` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 30 | `  if (second && second.distance - best.distance < margin) return { status: 'ambiguous', best, second };` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 31 | `  return { status: 'match', best, second: second \|\| null };` | Returns a result or changes the current program flow. |
| 32 | `}` | Closes the current function, object, array, callback, or expression. |
| 33 | `` | Blank line used to separate related code sections and improve readability. |
| 34 | `function validCoordinates(value) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 35 | `  return Boolean(value && Number.isFinite(value.lat) && value.lat >= -90 && value.lat <= 90 &&` | Returns a result or changes the current program flow. |
| 36 | `    Number.isFinite(value.lng) && value.lng >= -180 && value.lng <= 180 &&` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 37 | `    Number.isFinite(value.accuracy) && value.accuracy >= 0 && value.accuracy <= 10000);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 38 | `}` | Closes the current function, object, array, callback, or expression. |
| 39 | `` | Blank line used to separate related code sections and improve readability. |
| 40 | `function haversineMeters(a, b) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 41 | `  const radians = degrees => degrees * Math.PI / 180;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 42 | `  const dLat = radians(b.lat - a.lat), dLng = radians(b.lng - a.lng);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 43 | `  const lat1 = radians(a.lat), lat2 = radians(b.lat);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 44 | `  const h = Math.sin(dLat / 2) ** 2 + Math.cos(lat1) * Math.cos(lat2) * Math.sin(dLng / 2) ** 2;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 45 | `  return 2 * EARTH_RADIUS_M * Math.asin(Math.sqrt(Math.min(1, h)));` | Returns a result or changes the current program flow. |
| 46 | `}` | Closes the current function, object, array, callback, or expression. |
| 47 | `` | Blank line used to separate related code sections and improve readability. |
| 48 | `function checkGeofence(coordinates, zone, maxAccuracy = 100) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 49 | `  if (!zone \|\| !Number.isFinite(zone.lat) \|\| !Number.isFinite(zone.lng) \|\| !Number.isFinite(zone.radiusM)) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 50 | `    return { status: 'not-configured', inside: null, distanceM: null };` | Returns a result or changes the current program flow. |
| 51 | `  }` | Closes the current function, object, array, callback, or expression. |
| 52 | `  if (!validCoordinates(coordinates)) return { status: 'invalid-location', inside: null, distanceM: null };` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 53 | `  const distanceM = haversineMeters(coordinates, zone);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 54 | `  if (coordinates.accuracy > maxAccuracy) return { status: 'low-accuracy', inside: null, distanceM: Math.round(distanceM) };` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 55 | `  if (distanceM + coordinates.accuracy <= zone.radiusM) return { status: 'inside', inside: true, distanceM: Math.round(distanceM) };` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 56 | `  if (distanceM - coordinates.accuracy > zone.radiusM) return { status: 'outside', inside: false, distanceM: Math.round(distanceM) };` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 57 | `  return { status: 'uncertain', inside: null, distanceM: Math.round(distanceM) };` | Returns a result or changes the current program flow. |
| 58 | `}` | Closes the current function, object, array, callback, or expression. |
| 59 | `` | Blank line used to separate related code sections and improve readability. |
| 60 | `function dateInZone(date = new Date(), timeZone = 'Asia/Kolkata') {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 61 | `  const parts = new Intl.DateTimeFormat('en', { timeZone, year: 'numeric', month: '2-digit', day: '2-digit' }).formatToParts(date);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 62 | `  const values = Object.fromEntries(parts.map(p => [p.type, p.value]));` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 63 | `  return \`${values.year}-${values.month}-${values.day}\`;` | Returns a result or changes the current program flow. |
| 64 | `}` | Closes the current function, object, array, callback, or expression. |
| 65 | `` | Blank line used to separate related code sections and improve readability. |
| 66 | `function cleanText(value, max = 80) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 67 | `  return typeof value === 'string' ? value.replace(/[\u0000-\u001f\u007f<>]/g, '').replace(/\s+/g, ' ').trim().slice(0, max) : '';` | Returns a result or changes the current program flow. |
| 68 | `}` | Closes the current function, object, array, callback, or expression. |
| 69 | `` | Blank line used to separate related code sections and improve readability. |
| 70 | `function cleanStudentInput(input = {}) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 71 | `  const name = cleanText(input.name, 80);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 72 | `  const roll = cleanText(input.roll, 30);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 73 | `  if (!name \|\| !/^[A-Za-z0-9][A-Za-z0-9._\-/ ]*$/.test(roll)) return null;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 74 | `  const result = { name, roll };` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 75 | `  for (const [key, max] of Object.entries({ registrationNo: 40, department: 80, semester: 30, batch: 30, className: 40, phone: 30 })) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 76 | `    const value = cleanText(input[key], max);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 77 | `    if (value) result[key] = value;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 78 | `  }` | Closes the current function, object, array, callback, or expression. |
| 79 | `  const email = cleanText(input.email, 254).toLowerCase();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 80 | `  if (email) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 81 | `    if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) return null;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 82 | `    result.email = email;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 83 | `  }` | Closes the current function, object, array, callback, or expression. |
| 84 | `  return result;` | Returns a result or changes the current program flow. |
| 85 | `}` | Closes the current function, object, array, callback, or expression. |
| 86 | `` | Blank line used to separate related code sections and improve readability. |
| 87 | `function cleanAlertInput(input = {}) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 88 | `  const category = cleanText(input.category, 60);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 89 | `  const description = cleanText(input.description, 500);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 90 | `  if (!category \|\| !description) return null;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 91 | `  const priority = ['Critical', 'High', 'Medium', 'Low'].includes(input.priority) ? input.priority : 'Medium';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 92 | `  const result = { category, description, priority };` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 93 | `  const locationName = cleanText(input.locationName, 100);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 94 | `  if (locationName) result.locationName = locationName;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 95 | `  if (validCoordinates(input.coordinates)) result.coordinates = { lat: input.coordinates.lat, lng: input.coordinates.lng };` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 96 | `  return result;` | Returns a result or changes the current program flow. |
| 97 | `}` | Closes the current function, object, array, callback, or expression. |
| 98 | `` | Blank line used to separate related code sections and improve readability. |
| 99 | `module.exports = { isEmbedding, euclidean, rankEmbedding, matchEmbedding, validCoordinates, haversineMeters,` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 100 | `  checkGeofence, dateInZone, cleanText, cleanStudentInput, cleanAlertInput };` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |

## `live-monitoring.html`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `<!doctype html><html><head><meta charset="utf-8"><meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'self' https://cdn.socket.io https://unpkg.co...` | Declares document information for the browser. |
| 2 | `<script src="js/theme.js"></script></head><body><div id="nav"></div><main><h1>Live AI Camera Monitoring</h1><p>Camera preview is opt-in and only runs after an authorized operato...` | Loads or starts JavaScript that powers page behaviour. |

## `public/admin-dashboard.js`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `'use strict';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 2 | `document.addEventListener('DOMContentLoaded', () => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 3 | `  setupAdminTabs();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 4 | `  el('checkSystemStatus')?.addEventListener('click', checkSystemStatus);` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 5 | `  loadAdminDashboard();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 6 | `});` | Closes the current function, object, array, callback, or expression. |
| 7 | `` | Blank line used to separate related code sections and improve readability. |
| 8 | `function setupAdminTabs() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 9 | `  const tabs = [...document.querySelectorAll('[data-tab]')];` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 10 | `  const panels = [...document.querySelectorAll('[data-panel]')];` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 11 | `  function activate(name, updateHash = true) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 12 | `    const target = tabs.some(tab => tab.dataset.tab === name) ? name : 'overview';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 13 | `    tabs.forEach(tab => {` | Defines an arrow function, often used as a short callback or reusable operation. |
| 14 | `      const active = tab.dataset.tab === target;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 15 | `      tab.classList.toggle('is-active', active);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 16 | `      tab.setAttribute('aria-selected', String(active));` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 17 | `      tab.tabIndex = active ? 0 : -1;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 18 | `    });` | Closes the current function, object, array, callback, or expression. |
| 19 | `    panels.forEach(panel => { panel.hidden = panel.dataset.panel !== target; });` | Defines an arrow function, often used as a short callback or reusable operation. |
| 20 | `    if (updateHash) history.replaceState(null, '', \`#${target}\`);` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 21 | `  }` | Closes the current function, object, array, callback, or expression. |
| 22 | `  tabs.forEach((tab, index) => {` | Defines an arrow function, often used as a short callback or reusable operation. |
| 23 | `    tab.addEventListener('click', () => activate(tab.dataset.tab));` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 24 | `    tab.addEventListener('keydown', event => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 25 | `      if (!['ArrowRight','ArrowLeft','Home','End'].includes(event.key)) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 26 | `      event.preventDefault();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 27 | `      const next = event.key === 'Home' ? 0 : event.key === 'End' ? tabs.length - 1 :` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 28 | `        (index + (event.key === 'ArrowRight' ? 1 : -1) + tabs.length) % tabs.length;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 29 | `      tabs[next].focus(); activate(tabs[next].dataset.tab);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 30 | `    });` | Closes the current function, object, array, callback, or expression. |
| 31 | `  });` | Closes the current function, object, array, callback, or expression. |
| 32 | `  activate(location.hash.slice(1), false);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 33 | `}` | Closes the current function, object, array, callback, or expression. |
| 34 | `` | Blank line used to separate related code sections and improve readability. |
| 35 | `async function checkSystemStatus() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 36 | `  const output = el('systemStatus');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 37 | `  const button = el('checkSystemStatus');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 38 | `  if (!output) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 39 | `  output.textContent = 'Checking API and database…';` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 40 | `  if (button) button.disabled = true;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 41 | `  try {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 42 | `    const response = await fetch('/api/health', { headers: { Accept: 'application/json' }, cache: 'no-store' });` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 43 | `    if (!response.ok) throw new Error(\`API returned HTTP ${response.status}\`);` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 44 | `    const data = await response.json();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 45 | `    output.textContent = \`API: Online · Database: ${data.database \|\| 'status unavailable'} · Checked: ${new Date(data.time \|\| Date.now()).toLocaleString()}\`;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 46 | `  } catch (error) {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 47 | `    output.textContent = \`Connection check failed: ${error.message}\`;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 48 | `  } finally { if (button) button.disabled = false; }` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 49 | `}` | Closes the current function, object, array, callback, or expression. |
| 50 | `` | Blank line used to separate related code sections and improve readability. |
| 51 | `async function loadAdminDashboard() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 52 | `  if (!await requireRole(['admin'])) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 53 | `  try {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 54 | `    const [stats, students, users, geofence, audit, attendance] = await Promise.all([` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 55 | `      api('/dashboard'), api('/students'), api('/users'), api('/geofence'), api('/audit'), api(\`/attendance?date=${encodeURIComponent(appTodayKolkata())}\`)` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 56 | `    ]);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 57 | `    const statsNode = el('stats');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 58 | `    if (statsNode) statsNode.innerHTML = Object.entries(stats).map(([key, value]) => \`<article class="card"><small>${esc(key.replace(/[A-Z]/g, ' $&'))}</small><h2>${esc(value)}...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 59 | `    renderRoster(students); renderUsers(users); renderGeofence(geofence); renderAudit(audit); renderAttendanceRows('attendanceRows', attendance);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 60 | `    el('studentForm').addEventListener('submit', createStudent);` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 61 | `    el('userForm').addEventListener('submit', createUser);` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 62 | `    el('geofenceForm').addEventListener('submit', saveGeofence);` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 63 | `    el('refreshAdmin')?.addEventListener('click', loadAdminDashboard);` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 64 | `    el('exportRoster')?.addEventListener('click', exportRosterCsv);` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 65 | `    el('deactivateAllStudents')?.addEventListener('click', deactivateAllStudents);` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 66 | `    connectSocket(row => { addRealtimeAttendance('attendanceRows', row); refreshAdminStats(); });` | Defines an arrow function, often used as a short callback or reusable operation. |
| 67 | `  } catch (error) { notice(error.message); }` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 68 | `}` | Closes the current function, object, array, callback, or expression. |
| 69 | `` | Blank line used to separate related code sections and improve readability. |
| 70 | `async function refreshAdminStats() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 71 | `  try {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 72 | `    const stats = await api('/dashboard');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 73 | `    el('stats').innerHTML = Object.entries(stats).map(([key, value]) => \`<article class="card"><small>${esc(key.replace(/[A-Z]/g, ' $&'))}</small><h2>${esc(value)}</h2></articl...` | Defines an arrow function, often used as a short callback or reusable operation. |
| 74 | `  } catch (error) { notice(error.message); }` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 75 | `}` | Closes the current function, object, array, callback, or expression. |
| 76 | `` | Blank line used to separate related code sections and improve readability. |
| 77 | `function renderRoster(students) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 78 | `  const root = el('roster');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 79 | `  root.innerHTML = students.map(student => \`<tr><td>${esc(student.name)}</td><td>${esc(student.roll)}</td><td>${esc(student.className \|\| '')}</td><td><button data-deactivate-...` | Defines an arrow function, often used as a short callback or reusable operation. |
| 80 | `  root.querySelectorAll('[data-deactivate-student]').forEach(button => { button.onclick = async () => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 81 | `    if (!confirm('Deactivate this student? Past attendance remains available in reports.')) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 82 | `    try { await api(\`/students/${encodeURIComponent(button.dataset.deactivateStudent)}\`, { method: 'DELETE' }); notice('Student deactivated.'); renderRoster(await api('/studen...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 83 | `    catch (error) { notice(error.message); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 84 | `  }; });` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 85 | `  root.querySelectorAll('[data-clear-template]').forEach(button => { button.onclick = async () => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 86 | `    if (!confirm('Permanently remove this student’s server face vectors? Past attendance remains available.')) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 87 | `    try { await api(\`/students/${encodeURIComponent(button.dataset.clearTemplate)}/face-templates\`, { method: 'DELETE' }); notice('Server face vectors removed.'); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 88 | `    catch (error) { notice(error.message); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 89 | `  }; });` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 90 | `}` | Closes the current function, object, array, callback, or expression. |
| 91 | `` | Blank line used to separate related code sections and improve readability. |
| 92 | `function renderUsers(users) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 93 | `  const root = el('users');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 94 | `  root.innerHTML = users.map(user => \`<tr><td>${esc(user.name)}</td><td>${esc(user.email)}</td><td>${esc(user.role)}</td><td>${esc((user.classes \|\| []).join(', '))}</td><td>$...` | Defines an arrow function, often used as a short callback or reusable operation. |
| 95 | `  root.querySelectorAll('[data-user-id]').forEach(button => { button.onclick = async () => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 96 | `    try { await api(\`/users/${encodeURIComponent(button.dataset.userId)}\`, { method: 'PATCH', body: JSON.stringify({ active: button.dataset.active === 'true' }) }); renderUser...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 97 | `    catch (error) { notice(error.message); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 98 | `  }; });` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 99 | `}` | Closes the current function, object, array, callback, or expression. |
| 100 | `` | Blank line used to separate related code sections and improve readability. |
| 101 | `function renderGeofence(data) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 102 | `  const state = el('geofenceState');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 103 | `  const form = el('geofenceForm');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 104 | `  if (!data.configured) { state.textContent = \`No campus boundary saved. GPS checks are informational${data.required ? ' (attendance is currently required to be inside campus)'...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 105 | `  const zone = data.geofence;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 106 | `  state.textContent = \`${zone.name \|\| 'Campus'} · radius ${zone.radiusM} m${data.required ? ' · required for server attendance' : ''}\`;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 107 | `  for (const [key, value] of Object.entries(zone)) if (form.elements[key]) form.elements[key].value = value;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 108 | `}` | Closes the current function, object, array, callback, or expression. |
| 109 | `` | Blank line used to separate related code sections and improve readability. |
| 110 | `function renderAudit(items) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 111 | `  const root = el('audit');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 112 | `  root.innerHTML = items.map(entry => \`<tr><td>${esc(new Date(entry.createdAt).toLocaleString())}</td><td>${esc(entry.actor?.name \|\| entry.actor?.email \|\| 'System')}</td><t...` | Defines an arrow function, often used as a short callback or reusable operation. |
| 113 | `}` | Closes the current function, object, array, callback, or expression. |
| 114 | `` | Blank line used to separate related code sections and improve readability. |
| 115 | `async function createStudent(event) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 116 | `  event.preventDefault();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 117 | `  const form = event.currentTarget;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 118 | `  const body = Object.fromEntries(new FormData(form).entries());` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 119 | `  try { await api('/students', { method: 'POST', body: JSON.stringify(body) }); form.reset(); notice('Student added to the server roster.'); renderRoster(await api('/students')); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 120 | `  catch (error) { notice(error.message); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 121 | `}` | Closes the current function, object, array, callback, or expression. |
| 122 | `` | Blank line used to separate related code sections and improve readability. |
| 123 | `async function createUser(event) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 124 | `  event.preventDefault();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 125 | `  const form = event.currentTarget, values = Object.fromEntries(new FormData(form).entries());` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 126 | `  const body = { ...values, classes: values.classes.split(',').map(value => value.trim()).filter(Boolean) };` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 127 | `  if (body.role === 'guard') body.classes = [];` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 128 | `  try { await api('/users', { method: 'POST', body: JSON.stringify(body) }); form.reset(); notice('Staff account created. Share the temporary password securely.'); renderUsers(a...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 129 | `  catch (error) { notice(error.message); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 130 | `}` | Closes the current function, object, array, callback, or expression. |
| 131 | `` | Blank line used to separate related code sections and improve readability. |
| 132 | `async function saveGeofence(event) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 133 | `  event.preventDefault();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 134 | `  const values = Object.fromEntries(new FormData(event.currentTarget).entries());` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 135 | `  const body = { name: values.name, lat: Number(values.lat), lng: Number(values.lng), radiusM: Number(values.radiusM) };` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 136 | `  try { const result = await api('/geofence', { method: 'PUT', body: JSON.stringify(body) }); renderGeofence(result); notice('Campus boundary saved.'); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 137 | `  catch (error) { notice(error.message); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 138 | `}` | Closes the current function, object, array, callback, or expression. |
| 139 | `` | Blank line used to separate related code sections and improve readability. |
| 140 | `` | Blank line used to separate related code sections and improve readability. |
| 141 | `async function deactivateAllStudents() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 142 | `  const confirmed = confirm('This will deactivate EVERY active registered student and remove all saved face templates. Historical attendance and audit records will remain. Conti...` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 143 | `  if (!confirmed) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 144 | `  const typed = prompt('Type CLEAR STUDENTS to confirm this action:');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 145 | `  if (typed !== 'CLEAR STUDENTS') { notice('Bulk clear cancelled.'); return; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 146 | `  const button = el('deactivateAllStudents');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 147 | `  if (button) button.disabled = true;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 148 | `  try {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 149 | `    const result = await api('/students/deactivate-all', { method: 'POST', body: '{}' });` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 150 | `    notice(\`${result.deactivated} student registration(s) deactivated. Historical attendance retained.\`);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 151 | `    const [students, stats, audit] = await Promise.all([api('/students'), api('/dashboard'), api('/audit')]);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 152 | `    renderRoster(students);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 153 | `    el('stats').innerHTML = Object.entries(stats).map(([key, value]) => \`<article class="card"><small>${esc(key.replace(/[A-Z]/g, ' $&'))}</small><h2>${esc(value)}</h2></articl...` | Defines an arrow function, often used as a short callback or reusable operation. |
| 154 | `    renderAudit(audit);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 155 | `  } catch (error) { notice(error.message); }` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 156 | `  finally { if (button) button.disabled = false; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 157 | `}` | Closes the current function, object, array, callback, or expression. |
| 158 | `` | Blank line used to separate related code sections and improve readability. |
| 159 | `async function exportRosterCsv() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 160 | `  try {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 161 | `    const rows = await api('/students');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 162 | `    const fields = ['name','roll','className','department','semester','batch','email'];` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 163 | `    const quote = value => \`"${String(value ?? '').replace(/"/g, '""')}"\`;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 164 | `    const csv = [fields.join(','), ...rows.map(row => fields.map(field => quote(row[field])).join(','))].join('\r\n');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 165 | `    const blob = new Blob([\`\uFEFF${csv}\`], { type: 'text/csv;charset=utf-8' });` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 166 | `    const url = URL.createObjectURL(blob);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 167 | `    const link = document.createElement('a');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 168 | `    link.href = url; link.download = \`facevector-student-roster-${appTodayKolkata()}.csv\`;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 169 | `    document.body.appendChild(link); link.click(); link.remove(); URL.revokeObjectURL(url);` | Reads or updates the browser page, its elements, or browser-provided information. |
| 170 | `    notice(\`Exported ${rows.length} active student record(s).\`);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 171 | `  } catch (error) { notice(error.message); }` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 172 | `}` | Closes the current function, object, array, callback, or expression. |

## `public/app.js`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `'use strict';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 2 | `const SERVER = (window.FV_SERVER_URL \|\| location.origin).replace(/\/+$/, '');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 3 | `const API = \`${SERVER}/api\`;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 4 | `let token = localStorage.getItem('fv-token') \|\| '';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 5 | `let me = null;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 6 | `` | Blank line used to separate related code sections and improve readability. |
| 7 | `async function api(path, opts = {}) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 8 | `  if (window.FV_SERVER_CONFIG_ERROR) throw Error(window.FV_SERVER_CONFIG_ERROR);` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 9 | `  let response;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 10 | `  try {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 11 | `    response = await fetch(API + path, {` | Sends a browser request to an API or resource; server-backed actions need a separately running backend. |
| 12 | `      ...opts,` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 13 | `      headers: { 'Content-Type': 'application/json', ...(token ? { Authorization: \`Bearer ${token}\` } : {}), ...(opts.headers \|\| {}) }` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 14 | `    });` | Closes the current function, object, array, callback, or expression. |
| 15 | `  } catch (error) {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 16 | `    if (error?.name === 'AbortError') throw error;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 17 | `    const setup = window.FV_SERVER_URL` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 18 | `      ? 'Check that the API server is running, its HTTPS URL is correct, and CLIENT_ORIGIN includes this GitHub Pages website origin.'` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 19 | `      : 'Start the FaceVector server with npm start, then open the website from the server address.';` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 20 | `    throw Error(\`FaceVector server is unavailable. ${setup}\`);` | Returns a result or changes the current program flow. |
| 21 | `  }` | Closes the current function, object, array, callback, or expression. |
| 22 | `  const isJson = (response.headers.get('content-type') \|\| '').includes('application/json');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 23 | `  const data = await response.json().catch(() => ({}));` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 24 | `  if (!response.ok) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 25 | `    if (response.status === 401 && token) { localStorage.removeItem('fv-token'); token = ''; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 26 | `    if (response.status === 404 \|\| !isJson) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 27 | `      const setup = window.FV_SERVER_URL` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 28 | `        ? 'Check that the FaceVector Node API is running and FV_SERVER_URL points to it. Also allow this website origin in CLIENT_ORIGIN.'` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 29 | `        : 'Start the FaceVector server with npm start, then open the website from the server address.';` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 30 | `      throw Error(\`FaceVector server is unavailable. ${setup}\`);` | Returns a result or changes the current program flow. |
| 31 | `    }` | Closes the current function, object, array, callback, or expression. |
| 32 | `    throw Error(data.error \|\| \`The FaceVector API returned HTTP ${response.status}.\`);` | Returns a result or changes the current program flow. |
| 33 | `  }` | Closes the current function, object, array, callback, or expression. |
| 34 | `  return data;` | Returns a result or changes the current program flow. |
| 35 | `}` | Closes the current function, object, array, callback, or expression. |
| 36 | `` | Blank line used to separate related code sections and improve readability. |
| 37 | `function el(id) { return document.getElementById(id); }` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 38 | `// esc() comes from js/main.js, which every portal page loads before this file.` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 39 | `function notice(message) { const node = el('notice'); if (node) node.textContent = message; }` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 40 | `` | Blank line used to separate related code sections and improve readability. |
| 41 | `const DASHBOARDS = { admin: 'admin-dashboard.html', guard: 'guard-dashboard.html', teacher: 'teacher-dashboard.html' };` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 42 | `// Only same-site page names such as "attendance.html" are accepted as a post-login destination.` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 43 | `function safeNext() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 44 | `  const value = new URLSearchParams(location.search).get('next') \|\| '';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 45 | `  return /^[a-z0-9-]+\.html$/i.test(value) ? value : '';` | Returns a result or changes the current program flow. |
| 46 | `}` | Closes the current function, object, array, callback, or expression. |
| 47 | `function afterLogin(role) { location.replace(role === 'teacher' ? (safeNext() \|\| DASHBOARDS.teacher) : DASHBOARDS[role]); }` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 48 | `` | Blank line used to separate related code sections and improve readability. |
| 49 | `function tokenIssuedAt(value) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 50 | `  try {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 51 | `    const payload = JSON.parse(atob(value.split('.')[1].replace(/-/g, '+').replace(/_/g, '/')));` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 52 | `    return Number(payload.iat) * 1000 \|\| 0;` | Returns a result or changes the current program flow. |
| 53 | `  } catch { return 0; }` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 54 | `}` | Closes the current function, object, array, callback, or expression. |
| 55 | `// Keeps a signed-in device signed in: a token older than a day is swapped for a fresh one.` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 56 | `async function refreshTokenIfNeeded() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 57 | `  if (!token \|\| Date.now() - tokenIssuedAt(token) < 24 * 60 * 60 * 1000) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 58 | `  try {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 59 | `    const data = await api('/auth/refresh', { method: 'POST', body: '{}' });` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 60 | `    if (data.token) { token = data.token; localStorage.setItem('fv-token', token); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 61 | `  } catch { /* the current token is still valid until it expires */ }` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 62 | `}` | Closes the current function, object, array, callback, or expression. |
| 63 | `` | Blank line used to separate related code sections and improve readability. |
| 64 | `async function login(role) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 65 | `  const email = el('email')?.value?.trim();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 66 | `  const password = el('password')?.value;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 67 | `  const button = document.querySelector(\`[data-login="${role}"]\`);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 68 | `  const label = \`Sign in as ${role === 'admin' ? 'Administrator' : role === 'guard' ? 'Security Guard' : 'Teacher'}\`;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 69 | `  if (!email \|\| !password) { notice('Enter your institutional email and password.'); return; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 70 | `  if (button) { button.disabled = true; button.textContent = 'Signing in…'; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 71 | `  notice('');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 72 | `  try {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 73 | `    const data = await api('/auth/login', { method: 'POST', body: JSON.stringify({ email, password, role }) });` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 74 | `    if (!data.token \|\| data.user?.role !== role) throw Error('The server returned an invalid sign-in response.');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 75 | `    token = data.token; me = data.user; localStorage.setItem('fv-token', token);` | Reads or writes browser storage so local interface data can persist on this device. |
| 76 | `    afterLogin(role);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 77 | `  } catch (error) {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 78 | `    notice(error.message \|\| 'Could not sign in. Please try again.');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 79 | `    if (button) { button.disabled = false; button.textContent = label; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 80 | `  }` | Closes the current function, object, array, callback, or expression. |
| 81 | `}` | Closes the current function, object, array, callback, or expression. |
| 82 | `` | Blank line used to separate related code sections and improve readability. |
| 83 | `// On a sign-in page: if this device already holds a valid session, skip the form.` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 84 | `async function registerTeacher() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 85 | `  const value = id => el(id)?.value?.trim() \|\| '';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 86 | `  const button = el('registerSubmit');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 87 | `  const name = value('regName');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 88 | `  const email = value('regEmail').toLowerCase();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 89 | `  const classes = value('regClasses');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 90 | `  const password = el('regPassword')?.value \|\| '';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 91 | `  const confirmation = el('regPasswordConfirm')?.value \|\| '';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 92 | `  if (name.length < 2) { notice('Enter your full name.'); el('regName')?.focus(); return; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 93 | `  if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) { notice('Enter a valid email address.'); el('regEmail')?.focus(); return; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 94 | `  if (!classes.trim()) { notice('Enter at least one class you teach.'); el('regClasses')?.focus(); return; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 95 | `  if (password.length < 8) { notice('Your password must contain at least 8 characters.'); el('regPassword')?.focus(); return; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 96 | `  if (password !== confirmation) { notice('The passwords do not match.'); el('regPasswordConfirm')?.focus(); return; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 97 | `  if (button) { button.disabled = true; button.textContent = 'Creating account…'; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 98 | `  notice('');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 99 | `  try {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 100 | `    const data = await api('/auth/register-teacher', { method: 'POST', body: JSON.stringify({ name, email, classes, password, code: value('regCode') }) });` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 101 | `    if (!data.token \|\| data.user?.role !== 'teacher') throw Error('The server returned an invalid registration response.');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 102 | `    token = data.token; me = data.user; localStorage.setItem('fv-token', token);` | Reads or writes browser storage so local interface data can persist on this device. |
| 103 | `    afterLogin('teacher');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 104 | `  } catch (error) {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 105 | `    const message = error.message \|\| 'Could not register. Please try again.';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 106 | `    notice(/already exists\|duplicate/i.test(message)` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 107 | `      ? 'An account with this email already exists. Please sign in.'` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 108 | `      : message);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 109 | `    if (/access code/i.test(message) && el('codeBox')) el('codeBox').hidden = false;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 110 | `    if (button) { button.disabled = false; button.textContent = 'Register and sign in'; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 111 | `  }` | Closes the current function, object, array, callback, or expression. |
| 112 | `}` | Closes the current function, object, array, callback, or expression. |
| 113 | `function showTeacherForm(register) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 114 | `  if (el('loginForm')) el('loginForm').hidden = register;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 115 | `  if (el('registerForm')) el('registerForm').hidden = !register;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 116 | `  notice('');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 117 | `}` | Closes the current function, object, array, callback, or expression. |
| 118 | `` | Blank line used to separate related code sections and improve readability. |
| 119 | `async function resumeSession() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 120 | `  const button = document.querySelector('[data-login]');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 121 | `  if (!token \|\| !button) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 122 | `  const role = button.dataset.login;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 123 | `  try {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 124 | `    me = (await api('/me')).user;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 125 | `    if (me.role === role) { notice('You are already signed in. Opening…'); afterLogin(role); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 126 | `  } catch { /* expired or unreachable: show the normal form */ }` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 127 | `}` | Closes the current function, object, array, callback, or expression. |
| 128 | `` | Blank line used to separate related code sections and improve readability. |
| 129 | `async function requireRole(roles) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 130 | `  if (!token) { location.replace(\`${roles[0]}-login.html${location.pathname.endsWith('attendance.html') ? '?next=attendance.html' : ''}\`); return false; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 131 | `  try {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 132 | `    me = (await api('/me')).user;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 133 | `    if (!roles.includes(me.role)) throw Error('This account is not authorized for this page.');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 134 | `    await refreshTokenIfNeeded();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 135 | `    return true;` | Returns a result or changes the current program flow. |
| 136 | `  } catch (error) {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 137 | `    // api() already discards the token on a 401; a network failure keeps the user signed in.` | Comment/documentation: explains the nearby code for developers; it is not an instruction executed by the browser. |
| 138 | `    notice(error.message);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 139 | `    if (!token && location.pathname.endsWith('-dashboard.html')) location.replace(\`${roles[0]}-login.html\`);` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 140 | `    return false;` | Returns a result or changes the current program flow. |
| 141 | `  }` | Closes the current function, object, array, callback, or expression. |
| 142 | `}` | Closes the current function, object, array, callback, or expression. |
| 143 | `` | Blank line used to separate related code sections and improve readability. |
| 144 | `function logout() { localStorage.removeItem('fv-token'); token = ''; location.href = 'index.html'; }` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 145 | `function clock() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 146 | `  const now = new Date();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 147 | `  const date = new Intl.DateTimeFormat('en-IN', { timeZone: 'Asia/Kolkata', weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' });` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 148 | `  const time = new Intl.DateTimeFormat('en-IN', { timeZone: 'Asia/Kolkata', hour: '2-digit', minute: '2-digit', second: '2-digit', hour12: true });` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 149 | `  if (el('clock')) el('clock').textContent = \`${date.format(now)} · ${time.format(now)} IST\`;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 150 | `}` | Closes the current function, object, array, callback, or expression. |
| 151 | `setInterval(clock, 1000);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 152 | `document.addEventListener('DOMContentLoaded', () => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 153 | `  clock();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 154 | `  resumeSession();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 155 | `  if (el('registerForm')) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 156 | `    el('showLogin').onclick = () => showTeacherForm(false);` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 157 | `    el('showRegister').onclick = () => showTeacherForm(true);` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 158 | `    el('registerForm').addEventListener('submit', event => { event.preventDefault(); registerTeacher(); });` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 159 | `    if (new URLSearchParams(location.search).get('register')) showTeacherForm(true);` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 160 | `  }` | Closes the current function, object, array, callback, or expression. |
| 161 | `  document.querySelectorAll('[data-login]').forEach(button => { if (!button.closest('form')) button.onclick = () => login(button.dataset.login); });` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 162 | `  const loginForm = el('loginForm');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 163 | `  if (loginForm) loginForm.addEventListener('submit', event => { event.preventDefault(); const button = loginForm.querySelector('[data-login]'); if (button) login(button.dataset...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 164 | `  for (const [toggleId, fieldId] of [['togglePassword', 'password'], ['toggleRegPassword', 'regPassword']]) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 165 | `    const toggle = el(toggleId);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 166 | `    if (!toggle) continue;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 167 | `    toggle.addEventListener('click', () => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 168 | `      const field = el(fieldId);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 169 | `      if (!field) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 170 | `      const show = field.type === 'password';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 171 | `      field.type = show ? 'text' : 'password';` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 172 | `      toggle.setAttribute('aria-label', show ? 'Hide password' : 'Show password');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 173 | `      toggle.setAttribute('title', show ? 'Hide password' : 'Show password');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 174 | `      toggle.setAttribute('aria-pressed', String(show));` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 175 | `      const showIcon = toggle.querySelector('.password-icon-show');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 176 | `      const hideIcon = toggle.querySelector('.password-icon-hide');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 177 | `      if (showIcon) showIcon.hidden = show;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 178 | `      if (hideIcon) hideIcon.hidden = !show;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 179 | `    });` | Closes the current function, object, array, callback, or expression. |
| 180 | `  }` | Closes the current function, object, array, callback, or expression. |
| 181 | `  document.querySelectorAll('[data-logout]').forEach(button => { button.onclick = logout; });` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 182 | `  if (el('createSession')) el('createSession').onclick = createSession;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 183 | `  if (el('recordAttendance')) el('recordAttendance').onclick = recordAttendance;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 184 | `  if (el('notifyPermission')) el('notifyPermission').onclick = requestNotificationPermission;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 185 | `});` | Closes the current function, object, array, callback, or expression. |
| 186 | `` | Blank line used to separate related code sections and improve readability. |
| 187 | `async function dashboard(role) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 188 | `  if (!await requireRole([role])) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 189 | `  const data = await api('/dashboard');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 190 | `  if (role === 'guard') { renderAlerts(data.alerts \|\| []); connectSocket(); return; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 191 | `  const stats = el('stats');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 192 | `  if (stats) stats.innerHTML = Object.entries(data).map(([key, value]) => \`<article class="card"><small>${esc(key.replace(/[A-Z]/g, ' $&'))}</small><h2>${esc(value)}</h2></arti...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 193 | `  if (role === 'teacher') {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 194 | `    const rows = await api('/students');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 195 | `    if (el('students')) el('students').innerHTML = rows.map(student => \`<tr><td>${esc(student.name)}</td><td>${esc(student.roll)}</td><td>${esc(student.className \|\| '')}</td>...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 196 | `    if (el('studentId')) el('studentId').innerHTML = rows.map(student => \`<option value="${esc(student._id)}">${esc(student.name)} · ${esc(student.roll)}</option>\`).join('');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 197 | `    const recent = await api(\`/attendance?date=${encodeURIComponent(appTodayKolkata())}\`);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 198 | `    renderAttendanceRows('attendanceRows', recent);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 199 | `    await renderSessions();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 200 | `    connectSocket(row => {` | Defines an arrow function, often used as a short callback or reusable operation. |
| 201 | `      addRealtimeAttendance('attendanceRows', row);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 202 | `      if (row.session?.teacher === me?.id \|\| row.session?.teacher?._id === me?.id) notice(\`Attendance recorded for ${row.student?.name \|\| 'a student'}.\`);` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 203 | `      api('/dashboard').then(data => { if (el('stats')) el('stats').innerHTML = Object.entries(data).map(([key, value]) => \`<article class="card"><small>${esc(key.replace(/[A-Z...` | Defines an arrow function, often used as a short callback or reusable operation. |
| 204 | `    });` | Closes the current function, object, array, callback, or expression. |
| 205 | `  }` | Closes the current function, object, array, callback, or expression. |
| 206 | `}` | Closes the current function, object, array, callback, or expression. |
| 207 | `` | Blank line used to separate related code sections and improve readability. |
| 208 | `function appTodayKolkata() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 209 | `  const parts = new Intl.DateTimeFormat('en', { timeZone: 'Asia/Kolkata', year: 'numeric', month: '2-digit', day: '2-digit' }).formatToParts(new Date());` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 210 | `  const value = Object.fromEntries(parts.map(part => [part.type, part.value]));` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 211 | `  return \`${value.year}-${value.month}-${value.day}\`;` | Returns a result or changes the current program flow. |
| 212 | `}` | Closes the current function, object, array, callback, or expression. |
| 213 | `function attendanceRowHtml(row) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 214 | `  return \`<tr data-attendance-id="${esc(row._id)}"><td>${esc(row.student?.name \|\| 'Student')}</td><td>${esc(row.student?.roll \|\| '')}</td><td>${esc(row.session?.className \...` | Returns a result or changes the current program flow. |
| 215 | `}` | Closes the current function, object, array, callback, or expression. |
| 216 | `function renderAttendanceRows(targetId, rows) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 217 | `  const root = el(targetId);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 218 | `  if (root) root.innerHTML = rows.map(attendanceRowHtml).join('') \|\| '<tr><td colspan="5">No server attendance recorded today.</td></tr>';` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 219 | `}` | Closes the current function, object, array, callback, or expression. |
| 220 | `function addRealtimeAttendance(targetId, row) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 221 | `  const root = el(targetId);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 222 | `  if (!root \|\| !row?._id \|\| [...root.querySelectorAll('[data-attendance-id]')].some(item => item.dataset.attendanceId === String(row._id))) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 223 | `  if (root.querySelector('td[colspan]')) root.innerHTML = '';` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 224 | `  root.insertAdjacentHTML('afterbegin', attendanceRowHtml(row));` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 225 | `  while (root.rows.length > 50) root.deleteRow(root.rows.length - 1);` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 226 | `}` | Closes the current function, object, array, callback, or expression. |
| 227 | `` | Blank line used to separate related code sections and improve readability. |
| 228 | `async function renderSessions() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 229 | `  const node = el('sessions');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 230 | `  if (!node) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 231 | `  const rows = await api('/sessions?status=open');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 232 | `  const classSelect = el('className');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 233 | `  if (classSelect && me?.role === 'teacher') {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 234 | `    const selectedClass = classSelect.value;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 235 | `    const classes = [...new Set((me.classes \|\| []).filter(Boolean))].sort((a, b) => a.localeCompare(b));` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 236 | `    classSelect.innerHTML = '<option value="">Choose an assigned class</option>' + classes.map(name => \`<option value="${esc(name)}">${esc(name)}</option>\`).join('');` | Defines an arrow function, often used as a short callback or reusable operation. |
| 237 | `    if (classes.includes(selectedClass)) classSelect.value = selectedClass;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 238 | `    classSelect.disabled = classes.length === 0;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 239 | `    if (!classes.length) notice('No classes are assigned to this teacher. Ask an administrator to assign a class.');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 240 | `  }` | Closes the current function, object, array, callback, or expression. |
| 241 | `  const sessionSelect = el('sessionId');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 242 | `  if (sessionSelect) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 243 | `    const selected = sessionSelect.value;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 244 | `    sessionSelect.innerHTML = rows.map(session => \`<option value="${esc(session._id)}">${esc(session.className)} · ${esc(session.label \|\| 'Session')}</option>\`).join('');` | Defines an arrow function, often used as a short callback or reusable operation. |
| 245 | `    if (rows.some(session => session._id === selected)) sessionSelect.value = selected;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 246 | `  }` | Closes the current function, object, array, callback, or expression. |
| 247 | `  node.innerHTML = rows.map(session => \`<article class="card"><b>${esc(session.className)}</b> · ${esc(session.label \|\| 'Attendance session')}<small> Started ${esc(new Date(s...` | Defines an arrow function, often used as a short callback or reusable operation. |
| 248 | `  node.querySelectorAll('[data-stop-session]').forEach(button => { button.onclick = async () => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 249 | `    try { await api(\`/sessions/${encodeURIComponent(button.dataset.stopSession)}/stop\`, { method: 'PATCH', body: '{}' }); await renderSessions(); notice('Attendance session en...` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 250 | `    catch (error) { notice(error.message); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 251 | `  }; });` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 252 | `}` | Closes the current function, object, array, callback, or expression. |
| 253 | `` | Blank line used to separate related code sections and improve readability. |
| 254 | `async function createSession() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 255 | `  try {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 256 | `    const className = el('className')?.value;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 257 | `    if (!className) return notice('Choose one of your assigned classes first.');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 258 | `    const session = await api('/sessions', { method: 'POST', body: JSON.stringify({ className, label: el('label')?.value \|\| '' }) });` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 259 | `    notice(\`Session started: ${session._id}\`);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 260 | `    if (el('sessionId')) el('sessionId').value = session._id;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 261 | `    if (el('className')) el('className').value = '';` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 262 | `    if (el('label')) el('label').value = '';` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 263 | `    await renderSessions();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 264 | `  } catch (error) { notice(error.message); }` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 265 | `}` | Closes the current function, object, array, callback, or expression. |
| 266 | `` | Blank line used to separate related code sections and improve readability. |
| 267 | `function getGPS() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 268 | `  return new Promise((resolve, reject) => {` | Returns a result or changes the current program flow. |
| 269 | `    if (!navigator.geolocation) return reject(Error('Geolocation is not supported by this browser.'));` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 270 | `    navigator.geolocation.getCurrentPosition(position => resolve({ lat: position.coords.latitude, lng: position.coords.longitude, accuracy: position.coords.accuracy }),` | Defines an arrow function, often used as a short callback or reusable operation. |
| 271 | `      error => reject(Error(error.message \|\| 'Could not read your location.')), { enableHighAccuracy: true, timeout: 12000, maximumAge: 0 });` | Defines an arrow function, often used as a short callback or reusable operation. |
| 272 | `  });` | Closes the current function, object, array, callback, or expression. |
| 273 | `}` | Closes the current function, object, array, callback, or expression. |
| 274 | `` | Blank line used to separate related code sections and improve readability. |
| 275 | `async function recordAttendance() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 276 | `  try {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 277 | `    const gps = await getGPS();` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 278 | `    const data = await api('/attendance', { method: 'POST', body: JSON.stringify({ studentId: el('studentId').value, sessionId: el('sessionId').value, gps }) });` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 279 | `    notice(\`Attendance saved at ${new Date(data.checkIn).toLocaleString()}\`);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 280 | `  } catch (error) { notice(error.message); }` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 281 | `}` | Closes the current function, object, array, callback, or expression. |
| 282 | `` | Blank line used to separate related code sections and improve readability. |
| 283 | `function connectSocket(onAttendance) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 284 | `  if (!token) return null;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 285 | `  if (!window.io) { ensureSocketClient().then(loaded => { if (loaded) connectSocket(onAttendance); }).catch(() => {}); return null; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 286 | `  if (window.__fvSocket?.connected) return window.__fvSocket;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 287 | `  const socket = window.io(SERVER, { auth: { token } });` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 288 | `  window.__fvSocket = socket;` | Reads or updates the browser page, its elements, or browser-provided information. |
| 289 | `  socket.on('connect_error', () => notice('Live connection unavailable. Reload this page to reconnect.'));` | Defines an arrow function, often used as a short callback or reusable operation. |
| 290 | `  socket.on('security:alert', alert => {` | Defines an arrow function, often used as a short callback or reusable operation. |
| 291 | `    if (el('alerts')) api('/alerts').then(renderAlerts).catch(error => notice(error.message));` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 292 | `    showBrowserNotification(\`GUARDGEN: ${alert.category}\`, alert.description);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 293 | `  });` | Closes the current function, object, array, callback, or expression. |
| 294 | `  socket.on('security:update', alert => {` | Defines an arrow function, often used as a short callback or reusable operation. |
| 295 | `    if (el('alerts')) api('/alerts').then(renderAlerts).catch(error => notice(error.message));` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 296 | `    showBrowserNotification(\`GUARDGEN alert ${alert.status}\`, \`${alert.category}: ${alert.description}\`);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 297 | `  });` | Closes the current function, object, array, callback, or expression. |
| 298 | `  socket.on('attendance:new', row => { if (onAttendance) onAttendance(row); });` | Defines an arrow function, often used as a short callback or reusable operation. |
| 299 | `  return socket;` | Returns a result or changes the current program flow. |
| 300 | `}` | Closes the current function, object, array, callback, or expression. |
| 301 | `` | Blank line used to separate related code sections and improve readability. |
| 302 | `let socketClientPromise = null;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 303 | `function ensureSocketClient() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 304 | `  if (window.io) return Promise.resolve(true);` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 305 | `  if (socketClientPromise) return socketClientPromise;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 306 | `  socketClientPromise = fetch(\`${API}/health\`, { headers: token ? { Authorization: \`Bearer ${token}\` } : {} })` | Sends a browser request to an API or resource; server-backed actions need a separately running backend. |
| 307 | `    .then(response => { if (!response.ok) return false; return new Promise(resolve => {` | Defines an arrow function, often used as a short callback or reusable operation. |
| 308 | `      const script = document.createElement('script'); script.src = SERVER + '/socket.io/socket.io.js';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 309 | `      script.onload = () => resolve(Boolean(window.io)); script.onerror = () => resolve(false); document.head.appendChild(script);` | Reads or updates the browser page, its elements, or browser-provided information. |
| 310 | `    }); }).catch(() => false);` | Defines an arrow function, often used as a short callback or reusable operation. |
| 311 | `  return socketClientPromise;` | Returns a result or changes the current program flow. |
| 312 | `}` | Closes the current function, object, array, callback, or expression. |
| 313 | `` | Blank line used to separate related code sections and improve readability. |
| 314 | `function showBrowserNotification(title, body) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 315 | `  if (typeof Notification !== 'undefined' && Notification.permission === 'granted') new Notification(title, { body });` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 316 | `}` | Closes the current function, object, array, callback, or expression. |
| 317 | `async function requestNotificationPermission() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 318 | `  if (typeof Notification === 'undefined') return notice('Browser notifications are not supported.');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 319 | `  try { const permission = await Notification.requestPermission(); notice(permission === 'granted' ? 'Browser notifications enabled.' : 'Notification permission was not granted....` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 320 | `  catch { notice('Could not request notification permission.'); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 321 | `}` | Closes the current function, object, array, callback, or expression. |
| 322 | `` | Blank line used to separate related code sections and improve readability. |
| 323 | `function renderAlerts(items) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 324 | `  const list = el('alerts');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 325 | `  if (!list) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 326 | `  const canRespond = ['admin', 'guard'].includes(me?.role);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 327 | `  list.innerHTML = items.map(alert => {` | Defines an arrow function, often used as a short callback or reusable operation. |
| 328 | `    const actions = canRespond && alert.status !== 'resolved' ? \`<div class="row"><button data-alert-id="${esc(alert._id)}" data-action="acknowledged" ${alert.status === 'ackno...` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 329 | `    return \`<article class="card"><b>${esc(alert.priority)} · ${esc(alert.category)}</b><p>${esc(alert.description)}</p><small>${esc(new Date(alert.createdAt).toLocaleString())...` | Returns a result or changes the current program flow. |
| 330 | `  }).join('') \|\| '<p>No alerts.</p>';` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 331 | `}` | Closes the current function, object, array, callback, or expression. |
| 332 | `` | Blank line used to separate related code sections and improve readability. |
| 333 | `document.addEventListener('click', event => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 334 | `  const button = event.target.closest('[data-alert-id]');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 335 | `  if (button) updateAlert(button.dataset.alertId, button.dataset.action);` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 336 | `});` | Closes the current function, object, array, callback, or expression. |
| 337 | `async function updateAlert(id, status) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 338 | `  try { await api(\`/alerts/${encodeURIComponent(id)}\`, { method: 'PATCH', body: JSON.stringify({ status }) }); renderAlerts(await api('/alerts')); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 339 | `  catch (error) { notice(error.message); }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 340 | `}` | Closes the current function, object, array, callback, or expression. |

## `public/gps-monitoring.js`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `'use strict';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 2 | `document.addEventListener('DOMContentLoaded', () => { startGpsPage(); });` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 3 | `` | Blank line used to separate related code sections and improve readability. |
| 4 | `async function startGpsPage() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 5 | `  if (!await requireRole(['admin', 'teacher', 'guard'])) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 6 | `  if (!window.L) return notice('The map library did not load. Check the network connection and reload.');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 7 | `  const map = L.map('map').setView([22.5726, 88.3639], 12);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 8 | `  L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', { attribution: '© OpenStreetMap', maxZoom: 19 }).addTo(map);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 9 | `  const locate = el('locate'), stop = el('stopLocate'), status = el('geofenceStatus'), coords = el('coords');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 10 | `  let watchId = null, marker = null, accuracyCircle = null, campusCircle = null;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 11 | `  try {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 12 | `    const config = await api('/geofence');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 13 | `    if (config.configured) {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 14 | `      const zone = config.geofence;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 15 | `      campusCircle = L.circle([zone.lat, zone.lng], { radius: zone.radiusM, color: '#247b64', fillOpacity: 0.08 }).addTo(map);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 16 | `      campusCircle.bindPopup(\`${esc(zone.name \|\| 'Campus')} · ${zone.radiusM} m\`);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 17 | `      map.fitBounds(campusCircle.getBounds(), { padding: [24, 24] });` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 18 | `      status.textContent = \`Campus boundary: ${zone.name \|\| 'Campus'}, radius ${zone.radiusM} m${config.required ? ' (required for attendance)' : ''}.\`;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 19 | `    } else status.textContent = 'No campus boundary is configured. Your live coordinates will still be displayed.';` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 20 | `    locate.onclick = () => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 21 | `      if (!navigator.geolocation) return notice('Geolocation is not supported by this browser.');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 22 | `      if (watchId !== null) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 23 | `      notice('Requesting location permission…'); locate.disabled = true; stop.disabled = false;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 24 | `      watchId = navigator.geolocation.watchPosition(updateLocation, locationError, { enableHighAccuracy: true, timeout: 15000, maximumAge: 0 });` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 25 | `    };` | Closes the current function, object, array, callback, or expression. |
| 26 | `    stop.onclick = stopLiveLocation;` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 27 | `  } catch (error) { status.textContent = 'Could not load the campus boundary.'; notice(error.message); }` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 28 | `` | Blank line used to separate related code sections and improve readability. |
| 29 | `  async function updateLocation(position) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 30 | `    const point = { lat: position.coords.latitude, lng: position.coords.longitude, accuracy: position.coords.accuracy };` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 31 | `    if (!marker) marker = L.marker([point.lat, point.lng]).addTo(map);` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 32 | `    else marker.setLatLng([point.lat, point.lng]);` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 33 | `    if (!accuracyCircle) accuracyCircle = L.circle([point.lat, point.lng], { radius: point.accuracy, color: '#456c8a', fillOpacity: 0.08 }).addTo(map);` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 34 | `    else accuracyCircle.setLatLng([point.lat, point.lng]).setRadius(point.accuracy);` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 35 | `    map.setView([point.lat, point.lng], Math.max(map.getZoom(), 16));` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 36 | `    coords.textContent = \`${point.lat.toFixed(6)}, ${point.lng.toFixed(6)} · accuracy ${Math.round(point.accuracy)} m · updated ${new Date(position.timestamp).toLocaleTimeStrin...` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 37 | `    try {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 38 | `      const result = await api('/geofence/check', { method: 'POST', body: JSON.stringify({ coordinates: point }) });` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 39 | `      const labels = { inside: 'Inside campus boundary', outside: 'Outside campus boundary', uncertain: 'Location overlaps boundary; accuracy is not enough to decide', 'low-accu...` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 40 | `      status.textContent = \`${labels[result.status] \|\| result.status}${result.distanceM === null ? '' : \` · ${result.distanceM} m from campus centre\`}\`;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 41 | `      marker.bindPopup(\`${labels[result.status] \|\| result.status} · ±${Math.round(point.accuracy)} m\`);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 42 | `    } catch (error) { notice(error.message); }` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 43 | `    locate.disabled = false;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 44 | `    notice('Live location is active on this device.');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 45 | `  }` | Closes the current function, object, array, callback, or expression. |
| 46 | `` | Blank line used to separate related code sections and improve readability. |
| 47 | `  function locationError(error) {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 48 | `    const messages = { 1: 'Location permission was denied. Enable it in browser site settings to retry.', 2: 'The device could not determine your location.', 3: 'Location reques...` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 49 | `    notice(messages[error.code] \|\| 'Could not read the device location.');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 50 | `    stopLiveLocation();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 51 | `  }` | Closes the current function, object, array, callback, or expression. |
| 52 | `  function stopLiveLocation() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 53 | `    if (watchId !== null) navigator.geolocation.clearWatch(watchId);` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 54 | `    watchId = null; locate.disabled = false; stop.disabled = true;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 55 | `    notice('Live location stopped.');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 56 | `  }` | Closes the current function, object, array, callback, or expression. |
| 57 | `  window.addEventListener('pagehide', () => { if (watchId !== null) navigator.geolocation.clearWatch(watchId); });` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 58 | `}` | Closes the current function, object, array, callback, or expression. |

## `public/guard-dashboard.js`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `'use strict';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 2 | `document.addEventListener('DOMContentLoaded', async () => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 3 | `  try {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 4 | `    if (!await requireRole(['guard'])) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 5 | `    const alerts = await api('/alerts');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 6 | `    renderAlerts(alerts);` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 7 | `    connectSocket(() => api('/alerts').then(renderAlerts).catch(error => notice(error.message)));` | Defines an arrow function, often used as a short callback or reusable operation. |
| 8 | `  } catch (error) { notice(error.message \|\| 'Could not load GUARDGEN.'); }` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 9 | `});` | Closes the current function, object, array, callback, or expression. |

## `public/live-monitoring.js`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `'use strict';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 2 | `document.addEventListener('DOMContentLoaded', () => { startLiveMonitoring().catch(error => notice(error.message)); });` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 3 | `` | Blank line used to separate related code sections and improve readability. |
| 4 | `async function startLiveMonitoring() {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 5 | `  if (!await requireRole(['admin', 'teacher', 'guard'])) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 6 | `  const video = el('cam'), start = el('start'), stop = el('stop'), status = el('cameraStatus');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 7 | `  let stream = null;` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 8 | `  const setStatus = message => { if (status) status.textContent = message; };` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 9 | `  const stopCamera = () => {` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 10 | `    if (stream) stream.getTracks().forEach(track => track.stop());` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 11 | `    stream = null;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 12 | `    if (video) video.srcObject = null;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 13 | `    if (start) start.disabled = false;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 14 | `    if (stop) stop.disabled = true;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 15 | `    setStatus('Camera is off. No video is being recorded or uploaded.');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 16 | `  };` | Closes the current function, object, array, callback, or expression. |
| 17 | `  if (start) start.onclick = async () => {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 18 | `    if (!navigator.mediaDevices?.getUserMedia) return notice('Camera access requires HTTPS or localhost and a supported browser.');` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 19 | `    start.disabled = true;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 20 | `    try {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 21 | `      stream = await navigator.mediaDevices.getUserMedia({ video: { facingMode: 'environment' }, audio: false });` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 22 | `      video.srcObject = stream; await video.play(); stop.disabled = false;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 23 | `      setStatus('Camera preview is active on this device only. This page does not perform CCTV recording or face recognition.');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 24 | `    } catch (error) {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 25 | `      start.disabled = false;` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 26 | `      notice(error.name === 'NotAllowedError' ? 'Camera permission was denied. Allow camera access in browser settings.' : error.message \|\| 'Could not start camera.');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 27 | `      setStatus('Camera could not start.');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 28 | `    }` | Closes the current function, object, array, callback, or expression. |
| 29 | `  };` | Closes the current function, object, array, callback, or expression. |
| 30 | `  if (stop) { stop.disabled = true; stop.onclick = stopCamera; }` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 31 | `  window.addEventListener('pagehide', stopCamera);` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 32 | `  try {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 33 | `    if (me.role === 'guard') {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 34 | `      const alerts = await api('/alerts');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 35 | `      if (el('monitorSummary')) el('monitorSummary').textContent = \`${alerts.filter(item => item.status !== 'resolved').length} unresolved security alert(s)\`;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 36 | `    } else {` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 37 | `      const [sessions, attendance] = await Promise.all([api('/sessions?status=open'), api('/attendance')]);` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 38 | `      if (el('monitorSummary')) el('monitorSummary').textContent = \`${sessions.length} open session(s) · ${attendance.length} attendance record(s) available\`;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 39 | `      if (el('monitorSessions')) el('monitorSessions').innerHTML = sessions.map(item => \`<li>${esc(item.className)} · ${esc(item.label \|\| 'Attendance session')} · ${esc(item....` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 40 | `      connectSocket(row => { if (el('monitorSummary')) el('monitorSummary').textContent = \`New attendance: ${row.student?.name \|\| 'Student'} · ${new Date(row.checkIn \|\| Dat...` | Defines an arrow function, often used as a short callback or reusable operation. |
| 41 | `    }` | Closes the current function, object, array, callback, or expression. |
| 42 | `  } catch (error) { notice(error.message); }` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 43 | `}` | Closes the current function, object, array, callback, or expression. |

## `public/security-alerts.js`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `'use strict';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 2 | `document.addEventListener('DOMContentLoaded', async () => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 3 | `  try {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 4 | `    if (!await requireRole(['admin', 'guard', 'teacher'])) return;` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 5 | `    renderAlerts(await api('/alerts'));` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 6 | `    const form = el('alertForm');` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 7 | `    if (form) form.addEventListener('submit', async event => {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 8 | `      event.preventDefault();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 9 | `      const values = Object.fromEntries(new FormData(form).entries());` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 10 | `      try {` | Controls program flow by checking a condition, repeating work, or handling an error. |
| 11 | `        await api('/alerts', { method: 'POST', body: JSON.stringify(values) });` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 12 | `        form.reset();` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 13 | `        notice('Security alert submitted and shared with authorized staff.');` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 14 | `        renderAlerts(await api('/alerts'));` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 15 | `      } catch (error) { notice(error.message); }` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 16 | `    });` | Closes the current function, object, array, callback, or expression. |
| 17 | `    connectSocket(() => api('/alerts').then(renderAlerts).catch(error => notice(error.message)));` | Defines an arrow function, often used as a short callback or reusable operation. |
| 18 | `  } catch (error) { notice(error.message \|\| 'Could not load security alerts.'); }` | Executes part of the current frontend operation; see the surrounding function and related element for its specific role. |
| 19 | `});` | Closes the current function, object, array, callback, or expression. |

## `public/teacher-dashboard.js`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `'use strict';` | Declares a JavaScript mode, variable, function, or class used by the frontend. |
| 2 | `document.addEventListener('DOMContentLoaded', () => {` | Connects a user interaction (such as a click or change) to the function that handles it. |
| 3 | `  dashboard('teacher').catch(error => notice(error.message \|\| 'Could not load the teacher dashboard.'));` | Defines an arrow function, often used as a short callback or reusable operation. |
| 4 | `});` | Closes the current function, object, array, callback, or expression. |

## `records.html`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `<!DOCTYPE html>` | Declares the document as modern HTML5 so the browser uses standards mode. |
| 2 | `<html lang="en">` | Starts the HTML document and identifies its language. |
| 3 | `<head>` | Starts document metadata, page title, and linked resources. |
| 4 | `<meta charset="utf-8">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 5 | `<meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'self' https://cdn.jsdelivr.net; style-src 'self' https://fonts.googleapis.com; font-src https...` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 6 | `<meta name="referrer" content="no-referrer">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 7 | `<meta name="color-scheme" content="light dark">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 8 | `<meta name="theme-color" content="#ffffff">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 9 | `<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 10 | `<title>Records \| FaceVector Attendance</title>` | Sets the page title shown in the browser tab. |
| 11 | `<link rel="preconnect" href="https://fonts.googleapis.com"><link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>` | Loads an external font, stylesheet, icon, or related browser resource. |
| 12 | `<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&display=swap" rel="stylesheet">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 13 | `<link rel="stylesheet" href="css/style.css">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 14 | `<link rel="stylesheet" href="css/assistant.css">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 15 | `<script src="js/theme.js"></script>` | Loads or starts JavaScript that powers page behaviour. |
| 16 | `<link rel="stylesheet" href="css/professional.css">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 17 | `</head>` | Ends the metadata/resource section. |
| 18 | `<body>` | Starts the visible page content. |
| 19 | `<div id="nav"></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 20 | `<main>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 21 | `<h1>Attendance records</h1>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 22 | `<p class="lead">Every attendance mark with name, roll number, session, date and time. Filter, check percentages and download a CSV.</p>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 23 | `<div class="stats">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 24 | `  <div class="card stat"><b id="k1">0</b><span>Total records</span></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 25 | `  <div class="card stat"><b id="k2">0</b><span>Days with attendance</span></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 26 | `  <div class="card stat"><b id="k3">0</b><span>Registered people</span></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 27 | `  <div class="card stat"><b id="k4">0</b><span>Present today</span></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 28 | `</div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 29 | `<div class="card">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 30 | `  <div class="filters">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 31 | `    <div><label for="fdate">Date</label><input type="date" id="fdate"></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 32 | `    <div><label for="fsession">Session</label><select id="fsession"></select></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 33 | `    <div><label for="fsearch">Search name or roll</label><input id="fsearch" placeholder="Search..." autocomplete="off"></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 34 | `    <div class="row nomargin"><button class="btn alt" id="fclear">Clear filters</button><button class="btn" id="csv">Download CSV</button></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 35 | `  </div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 36 | `  <div class="scroll mt14"><table><thead><tr><th>Name</th><th>Roll</th><th>Session</th><th>Date</th><th>Time</th></tr></thead><tbody id="logs"></tbody></table></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 37 | `</div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 38 | `<h2 class="mt26">Attendance percentage per student</h2>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 39 | `<div class="card scroll"><table><thead><tr><th>Name</th><th>Roll</th><th>Days present</th><th>Progress</th><th>%</th></tr></thead><tbody id="summary"></tbody></table>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 40 | `  <p class="muted mt8 fs9">Percentage = days present / days on which attendance was taken. Red bar means below 75%.</p></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 41 | `</main>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 42 | `<div id="foot"></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 43 | `<script src="js/main.js"></script><script src="js/config.js"></script><script src="public/app.js"></script>` | Loads or starts JavaScript that powers page behaviour. |
| 44 | `<script src="js/records.js"></script><script src="js/assistant-core.js"></script><script src="js/assistant.js"></script>` | Loads or starts JavaScript that powers page behaviour. |
| 45 | `</body></html>` | Ends the visible page content. |

## `register.html`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `<!DOCTYPE html>` | Declares the document as modern HTML5 so the browser uses standards mode. |
| 2 | `<html lang="en">` | Starts the HTML document and identifies its language. |
| 3 | `<head>` | Starts document metadata, page title, and linked resources. |
| 4 | `<meta charset="utf-8">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 5 | `<meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'self' https://cdn.jsdelivr.net; style-src 'self' https://fonts.googleapis.com; font-src 'self...` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 6 | `<meta name="referrer" content="no-referrer">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 7 | `<meta name="color-scheme" content="light dark">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 8 | `<meta name="theme-color" content="#ffffff">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 9 | `<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 10 | `<title>Register face \| FaceVector Attendance</title>` | Sets the page title shown in the browser tab. |
| 11 | `<link rel="preconnect" href="https://fonts.googleapis.com"><link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>` | Loads an external font, stylesheet, icon, or related browser resource. |
| 12 | `<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&display=swap" rel="stylesheet">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 13 | `<link rel="stylesheet" href="css/style.css">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 14 | `<link rel="stylesheet" href="css/assistant.css">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 15 | `<script src="js/theme.js"></script>` | Loads or starts JavaScript that powers page behaviour. |
| 16 | `<link rel="stylesheet" href="css/professional.css">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 17 | `</head>` | Ends the metadata/resource section. |
| 18 | `<body>` | Starts the visible page content. |
| 19 | `<div id="nav"></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 20 | `<main>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 21 | `<h1>Register a face</h1>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 22 | `<p class="lead">Enter the details, start the camera (front or back camera on a phone), then capture 5 samples. Use good light, and turn your head slightly between samples. Video...` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 23 | `<div class="grid">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 24 | `  <div class="card">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 25 | `    <div class="cam"><video id="video" playsinline muted></video><canvas id="overlay"></canvas><div class="ph">Camera is off</div></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 26 | `    <div class="row">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 27 | `      <button class="btn alt" id="start">Start camera</button>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 28 | `      <button class="btn alt" id="flip" disabled>Switch camera</button><select id="camsel" class="camsel" aria-label="Choose camera" hidden></select>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 29 | `      <button class="btn" id="cap" disabled>Capture sample</button>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 30 | `      <span class="badge" id="quality">Camera off</span>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 31 | `    </div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 32 | `    <div class="status" id="status" role="status">Loading face models...</div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 33 | `  </div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 34 | `  <div class="card">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 35 | `    <label for="name">Full name</label><input id="name" placeholder="Full name" autocomplete="name" maxlength="60" required aria-required="true">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 36 | `    <div class="two">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 37 | `      <div><label for="roll">Roll / ID number</label><input id="roll" placeholder="Roll or ID number" autocomplete="off" maxlength="30" required aria-required="true"></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 38 | `      <div><label for="cls">Class / Section</label><input id="cls" placeholder="e.g. Class 10 - A" autocomplete="off" maxlength="40" required aria-required="true"></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 39 | `    </div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 40 | `    <h3>Samples: <span id="count">0</span> / 5</h3>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 41 | `    <div class="meter" id="bar"><i></i></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 42 | `    <label class="sync-consent"><input id="serverTemplateConsent" type="checkbox"> If signed in as a Teacher or Admin, I consent to sending these 128-number face vectors to the ...` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 43 | `    <div class="row"><button class="btn" id="save" disabled>Save person</button><button class="btn danger" id="reset">Clear samples</button></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 44 | `    <h3 class="mt22">Recently registered</h3>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 45 | `    <div class="scroll"><table><thead><tr><th>Name</th><th>Roll</th><th>Class</th></tr></thead><tbody id="recent"></tbody></table></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 46 | `  </div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 47 | `</div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 48 | `</main>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 49 | `<div id="foot"></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 50 | `<script src="js/main.js"></script>` | Loads or starts JavaScript that powers page behaviour. |
| 51 | `<script src="js/config.js"></script><script src="public/app.js"></script>` | Loads or starts JavaScript that powers page behaviour. |
| 52 | `<script src="https://cdn.jsdelivr.net/npm/@vladmandic/face-api@1.7.13/dist/face-api.js" crossorigin="anonymous"></script>` | Loads or starts JavaScript that powers page behaviour. |
| 53 | `<script src="js/face.js"></script><script src="js/register.js"></script><script src="js/assistant-core.js"></script><script src="js/assistant.js"></script>` | Loads or starts JavaScript that powers page behaviour. |
| 54 | `</body></html>` | Ends the visible page content. |

## `security-alerts.html`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `<!doctype html><html><head><meta charset="utf-8"><meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'self' https://cdn.socket.io https://unpkg.co...` | Declares document information for the browser. |
| 2 | `<script src="js/theme.js"></script></head><body><div id="nav"></div><main><header><a href="index.html">FaceVector</a><span id="clock"></span><button data-logout>Logout</button><...` | Loads or starts JavaScript that powers page behaviour. |
| 3 | `<section class="card"><h2>Report a security incident</h2><form id="alertForm" class="portal-grid"><label>Incident category<input name="category" required maxlength="60" placehol...` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 4 | `<section><h2>Recent alerts</h2><div id="alerts" class="portal-grid"></div></section></main><script src="js/main.js"></script><script src="js/config.js"></script><script src="pub...` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |

## `staff-dashboards.html`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `<!doctype html>` | Declares document information for the browser. |
| 2 | `<html lang="en"><head><meta charset="utf-8"><meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'self'; style-src 'self' https://fonts.googleapis....` | Starts the HTML document and identifies its language. |

## `teacher-dashboard.html`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `<!doctype html>` | Declares document information for the browser. |
| 2 | `<html lang="en"><head><meta charset="utf-8"><meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'self' https://cdn.socket.io https://unpkg.com; st...` | Starts the HTML document and identifies its language. |
| 3 | `<script src="js/theme.js"></script></head>` | Loads or starts JavaScript that powers page behaviour. |
| 4 | `<body><div id="nav"></div><main><header><a href="index.html">FaceVector</a><span id="clock"></span><button data-logout>Logout</button></header><h1>Teacher Dashboard</h1><p id="n...` | Starts the visible page content. |
| 5 | `<section class="card"><h2>Start attendance session</h2><label for="className">Assigned class</label><select id="className" required><option value="">Loading assigned classes…</o...` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 6 | `<section class="card"><h2>Open sessions</h2><div id="sessions" class="portal-grid"></div></section>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 7 | `<section class="card"><h2>Manual verified attendance</h2><p>Use only after checking the student's identity in person. GPS is an additional signal, not proof of identity.</p><lab...` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 8 | `<section class="card"><h2>Today's server attendance</h2><div class="scroll"><table><thead><tr><th>Student</th><th>Roll</th><th>Class/session</th><th>Check-in</th><th>Method</th>...` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 9 | `<section class="card"><h2>Assigned students</h2><table><thead><tr><th>Name</th><th>Roll</th><th>Class</th></tr></thead><tbody id="students"></tbody></table><p>Register the stude...` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 10 | `</main><script src="js/main.js"></script><script src="js/config.js"></script><script src="public/app.js"></script><script src="public/teacher-dashboard.js"></script></body></html>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |

## `teacher-login.html`

| Line | Source | Reason / purpose |
|---:|---|---|
| 1 | `<!doctype html>` | Declares document information for the browser. |
| 2 | `<html lang="en">` | Starts the HTML document and identifies its language. |
| 3 | `<head>` | Starts document metadata, page title, and linked resources. |
| 4 | `  <meta charset="utf-8">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 5 | `  <meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'self' https://cdn.jsdelivr.net https://unpkg.com; style-src 'self' https://fonts.googleapis...` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 6 | `  <meta name="viewport" content="width=device-width,initial-scale=1">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 7 | `  <meta name="theme-color" content="#102b35">` | Provides browser metadata such as encoding, viewport sizing, security policy, or theme colour. |
| 8 | `  <link rel="preconnect" href="https://fonts.googleapis.com">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 9 | `  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>` | Loads an external font, stylesheet, icon, or related browser resource. |
| 10 | `  <link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&display=swap" rel="stylesheet">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 11 | `  <title>Teacher Login \| FaceVector</title>` | Sets the page title shown in the browser tab. |
| 12 | `  <link rel="stylesheet" href="css/style.css">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 13 | `  <link rel="stylesheet" href="css/portal.css">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 14 | `  <link rel="stylesheet" href="css/professional.css">` | Loads an external font, stylesheet, icon, or related browser resource. |
| 15 | `  <script src="js/theme.js"></script>` | Loads or starts JavaScript that powers page behaviour. |
| 16 | `</head>` | Ends the metadata/resource section. |
| 17 | `<body>` | Starts the visible page content. |
| 18 | `  <div id="nav"></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 19 | `  <main class="portal portal-auth">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 20 | `    <a class="portal-back" href="index.html">← Back to FaceVector</a>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 21 | `    <section class="auth-panel">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 22 | `      <div class="auth-mark" aria-hidden="true">FV</div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 23 | `      <p class="auth-eyebrow">FACEVECTOR · SECURE PORTAL</p>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 24 | `      <h1>Teacher sign in</h1>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 25 | `      <p class="auth-description">Your classes, attendance sessions and student records.</p>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 26 | `      <form id="loginForm">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 27 | `        <label for="email">Institutional email</label>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 28 | `        <input id="email" name="email" type="email" autocomplete="username" maxlength="254" placeholder="you@institution.edu" required>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 29 | `        <label for="password">Password</label>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 30 | `        <div class="password-wrap">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 31 | `          <input id="password" name="password" type="password" autocomplete="current-password" maxlength="200" placeholder="Enter your password" required>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 32 | `          <button class="password-toggle" type="button" id="togglePassword" aria-label="Show password" aria-pressed="false" aria-controls="password" title="Show password">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 33 | `            <svg class="password-icon password-icon-show" viewBox="0 0 24 24" aria-hidden="true" focusable="false"><path d="M2 12s3.6-7 10-7 10 7 10 7-3.6 7-10 7S2 12 2 12Z"/><c...` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 34 | `            <svg class="password-icon password-icon-hide" viewBox="0 0 24 24" aria-hidden="true" focusable="false" hidden><path d="m3 3 18 18M10.6 10.6a2 2 0 0 0 2.8 2.8"/><path...` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 35 | `          </button>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 36 | `        </div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 37 | `        <button class="auth-submit" type="submit" data-login="teacher">Sign in as Teacher</button>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 38 | `        <p class="auth-alt">New teacher? <button type="button" class="link-btn" id="showRegister">Register</button></p>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 39 | `      </form>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 40 | `      <form id="registerForm" hidden>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 41 | `        <label for="regName">Full name</label>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 42 | `        <input id="regName" type="text" autocomplete="name" maxlength="80" placeholder="Your name" required>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 43 | `        <label for="regEmail">Email</label>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 44 | `        <input id="regEmail" type="email" autocomplete="username" maxlength="254" placeholder="you@institution.edu" required>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 45 | `        <label for="regClasses">Class(es) you teach</label>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 46 | `        <input id="regClasses" type="text" maxlength="200" placeholder="e.g. 10-A, 10-B" required>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 47 | `        <label for="regPassword">Create password (8+ characters)</label>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 48 | `        <div class="password-wrap">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 49 | `          <input id="regPassword" type="password" autocomplete="new-password" minlength="8" maxlength="200" placeholder="Create a password" required>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 50 | `          <button class="password-toggle" type="button" id="toggleRegPassword" aria-label="Show password" aria-pressed="false" aria-controls="regPassword" title="Show password">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 51 | `            <svg class="password-icon password-icon-show" viewBox="0 0 24 24" aria-hidden="true" focusable="false"><path d="M2 12s3.6-7 10-7 10 7 10 7-3.6 7-10 7S2 12 2 12Z"/><c...` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 52 | `            <svg class="password-icon password-icon-hide" viewBox="0 0 24 24" aria-hidden="true" focusable="false" hidden><path d="m3 3 18 18M10.6 10.6a2 2 0 0 0 2.8 2.8"/><path...` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 53 | `          </button>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 54 | `        </div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 55 | `        <label for="regPasswordConfirm">Confirm password</label>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 56 | `        <input id="regPasswordConfirm" type="password" autocomplete="new-password" minlength="8" maxlength="200" placeholder="Enter the same password again" required>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 57 | `        <div id="codeBox" hidden><label for="regCode">School access code</label>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 58 | `        <input id="regCode" type="text" autocomplete="off" maxlength="100" placeholder="Given by your college"></div>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 59 | `        <button class="auth-submit" type="submit" id="registerSubmit">Register and sign in</button>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 60 | `        <p class="auth-alt">Already registered? <button type="button" class="link-btn" id="showLogin">Sign in</button></p>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 61 | `      </form>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 62 | `      <p id="notice" class="auth-notice" role="status" aria-live="polite"></p>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 63 | `      <p class="auth-footnote">Sign in once on this device and you stay signed in, ready to take attendance.</p>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 64 | `    </section>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 65 | `    <nav class="auth-switch" aria-label="Other portals">` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 66 | `      <span>Other portals:</span>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 67 | `      <a href="teacher-login.html">Teacher</a>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 68 | `      <a href="admin-login.html">Admin</a>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 69 | `      <a href="guard-login.html">Guard</a>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 70 | `    </nav>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 71 | `  </main>` | Creates or closes a semantic/layout/form/media element; its attributes configure the element. |
| 72 | `  <script src="js/main.js"></script>` | Loads or starts JavaScript that powers page behaviour. |
| 73 | `  <script src="js/config.js"></script><script src="public/app.js"></script>` | Loads or starts JavaScript that powers page behaviour. |
| 74 | `</body>` | Ends the visible page content. |
| 75 | `</html>` | Closes the root HTML document. |
