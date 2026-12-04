<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Aruotes</title>
<meta name="description" content="Web developer. Builds ZVault, an encrypted file vault.">
<style>
  :root { --bg:#f6f4ef; --fg:#14130f; --mut:#6d6a60; --rule:#d6d2c5; --acc:#2f5bff;
          --serif:Georgia,"Times New Roman",serif; --mono:ui-monospace,Menlo,Consolas,monospace;
          --sans:system-ui,-apple-system,"Segoe UI",sans-serif; }
  @media (prefers-color-scheme: dark) {
    :root { --bg:#0b0c0f; --fg:#ecebe6; --mut:#8b8a83; --rule:#25272d; --acc:#7f9bff; }
  }
  * { box-sizing:border-box; }
  html { scroll-behavior:smooth; }
  body { margin:0; background:var(--bg); color:var(--fg); font:17px/1.65 var(--sans); }
  a { color:inherit; text-decoration:none; }
  .wrap { max-width:960px; margin:0 auto; padding:0 24px; }

  /* nav */
  nav { display:flex; justify-content:space-between; align-items:center; padding:26px 0;
        font:12px var(--mono); letter-spacing:.06em; text-transform:uppercase; color:var(--mut); }
  nav .name { font:22px var(--serif); letter-spacing:0; text-transform:none; color:var(--fg); }
  nav ul { display:flex; gap:28px; list-style:none; margin:0; padding:0; }
  nav ul a:hover { color:var(--fg); }

  /* hero */
  .hero { padding:110px 0 90px; position:relative; }
  .hero::before { content:""; position:absolute; left:-10%; top:20%; width:60%; height:70%;
        background:radial-gradient(closest-side,var(--acc),transparent); opacity:.10; pointer-events:none; }
  .meta { font:12px var(--mono); letter-spacing:.08em; text-transform:uppercase; color:var(--mut); }
  h1 { font:400 clamp(46px,9.5vw,112px)/1 var(--serif); letter-spacing:-.03em; margin:24px 0 28px; }
  h1 em, h2 em { color:var(--acc); font-style:italic; }
  .lede { max-width:46ch; font-size:19px; color:var(--mut); margin:0 0 36px; }
  .links a { margin-right:28px; padding-bottom:3px; border-bottom:1px solid var(--fg);
             background:linear-gradient(var(--acc),var(--acc)) 0 100%/0 1px no-repeat; transition:.3s; }
  .links a:hover { border-color:var(--acc); color:var(--acc); }

  /* ticker, css only */
  .ticker { border-block:1px solid var(--rule); overflow:hidden; white-space:nowrap; padding:15px 0;
            font:13px var(--mono); color:var(--mut); }
  .ticker div { display:inline-block; animation:scroll 30s linear infinite; }
  .ticker i { font-style:normal; color:var(--acc); margin:0 22px; }
  @keyframes scroll { to { transform:translateX(-50%); } }

  /* sections */
  section { padding:90px 0; border-bottom:1px solid var(--rule); }
  .num { font:12px var(--mono); letter-spacing:.08em; text-transform:uppercase; color:var(--mut); }
  h2 { font:400 clamp(34px,5.5vw,60px)/1.05 var(--serif); letter-spacing:-.02em; margin:14px 0 44px; }
  .row { display:grid; grid-template-columns:200px 1fr; gap:24px; padding:20px 0; border-top:1px solid var(--rule); }
  .row:last-child { border-bottom:1px solid var(--rule); }
  .row dt { font:12px var(--mono); letter-spacing:.06em; text-transform:uppercase; color:var(--mut); padding-top:4px; }
  .row dd { margin:0; }
  dl { margin:0; }
  .project h3 { font:400 44px/1.1 var(--serif); letter-spacing:-.02em; margin:0 0 14px; }
  .project p { max-width:56ch; color:var(--mut); margin:0 0 24px; }
  .project a.go { border-bottom:1px solid var(--fg); padding-bottom:3px; }
  .project a.go:hover { color:var(--acc); border-color:var(--acc); }
  .big { font:400 clamp(34px,6.5vw,78px)/1.05 var(--serif); letter-spacing:-.02em; margin:14px 0 36px; }
  .big a { color:var(--acc); border-bottom:1px solid var(--acc); }

  footer { padding:36px 0 56px; display:flex; justify-content:space-between; flex-wrap:wrap; gap:10px;
           font:12px var(--mono); color:var(--mut); }
  footer a:hover { color:var(--fg); }

  @media (max-width:700px) {
    nav ul { display:none; }
    .row { grid-template-columns:1fr; gap:4px; }
    .hero { padding:70px 0 60px; }
  }
  @media (prefers-reduced-motion: reduce) { .ticker div { animation:none; } html { scroll-behavior:auto; } }
</style>
</head>
<body id="top">
<div class="wrap">
  <nav>
    <a class="name" href="#top">Aruotes</a>
    <ul>
      <li><a href="#about">01 About</a></li>
      <li><a href="#work">02 Work</a></li>
      <li><a href="#tools">03 Tools</a></li>
      <li><a href="#contact">04 Contact</a></li>
    </ul>
  </nav>

  <header class="hero">
    <div class="meta">Web developer &middot; Freelance</div>
    <h1>I build things that <em>keep your data yours.</em></h1>
    <p class="lede">Web apps from database to interface. Currently working on ZVault, an encrypted file vault that runs in the browser.</p>
    <div class="links"><a href="#work">See the work</a><a href="#contact">Get in touch</a></div>
  </header>
</div>

<div class="ticker"><div>
  TypeScript<i>&#10022;</i>JavaScript<i>&#10022;</i>React<i>&#10022;</i>Next.js<i>&#10022;</i>Solidity<i>&#10022;</i>IPFS<i>&#10022;</i>Ethereum<i>&#10022;</i>AES-256-GCM<i>&#10022;</i>
  TypeScript<i>&#10022;</i>JavaScript<i>&#10022;</i>React<i>&#10022;</i>Next.js<i>&#10022;</i>Solidity<i>&#10022;</i>IPFS<i>&#10022;</i>Ethereum<i>&#10022;</i>AES-256-GCM<i>&#10022;</i>
</div></div>

<div class="wrap">
  <section id="about">
    <div class="num">01 &mdash; About</div>
    <h2>Front to back, <em>start to finish.</em></h2>
    <dl>
      <div class="row"><dt>Doing</dt><dd>Building ZVault and taking freelance projects.</dd></div>
      <div class="row"><dt>Learning</dt><dd>Smart-contract security, system design, performance.</dd></div>
      <div class="row"><dt>Open to</dt><dd>Freelance work and open-source collaboration.</dd></div>
    </dl>
  </section>

  <section id="work" class="project">
    <div class="num">02 &mdash; Work</div>
    <h2>One project, <em>done properly.</em></h2>
    <h3>ZVault</h3>
    <p>Files are encrypted with AES-256-GCM in the browser and stored on IPFS. The hash and owner are recorded on Ethereum Sepolia. Sharing re-wraps the key for the recipient with ECIES, so the server only ever sees ciphertext.</p>
    <a class="go" href="https://zvault.runs-on.dev/">Open ZVault &rarr;</a>
  </section>

  <section id="tools">
    <div class="num">03 &mdash; Tools</div>
    <h2>What I <em>use.</em></h2>
    <dl>
      <div class="row"><dt>Languages</dt><dd>TypeScript, JavaScript, Solidity</dd></div>
      <div class="row"><dt>Frontend</dt><dd>React, Next.js</dd></div>
      <div class="row"><dt>Storage and chain</dt><dd>IPFS, Ethereum</dd></div>
    </dl>
  </section>

  <section id="contact">
    <div class="num">04 &mdash; Contact</div>
    <div class="big">Have a project? <a href="mailto:TODO@example.com">Write to me.</a></div>
    <div class="links"><a href="mailto:TODO@example.com">TODO@example.com</a><a href="https://github.com/aruotes">GitHub</a></div>
  </section>

  <footer><span>&copy; 2026 Aruotes</span><a href="#top">Back to top &uarr;</a></footer>
</div>
</body>
</html>
