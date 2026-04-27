<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>动态指令路由：给大模型的技能操作手册体系</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Noto+Serif+SC:wght@400;600;700&family=Noto+Sans+SC:wght@300;400;500;700&family=JetBrains+Mono:wght@400;500&display=swap');

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  :root {
    --bg:       #f7f5f0;
    --bg2:      #ffffff;
    --bg3:      #f0ede6;
    --bg4:      #e8e4db;
    --border:   rgba(0,0,0,0.08);
    --border2:  rgba(0,0,0,0.15);
    --text:     #1a1916;
    --text2:    #5a554e;
    --text3:    #9a9488;
    --ink:      #2c2820;
    --accent:   #b85c2a;
    --accent2:  #2a7a5a;
    --accent3:  #2a4a8a;
    --accent4:  #7a2a6a;
    --code-bg:  #1a1916;
    --code-text:#d4cfbf;
  }

  html { scroll-behavior: smooth; }

  body {
    background: var(--bg);
    color: var(--text);
    font-family: 'Noto Sans SC', 'PingFang SC', sans-serif;
    font-size: 16px;
    line-height: 1.9;
    font-weight: 300;
  }

  /* ── NAV ── */
  nav {
    position: fixed; top: 0; left: 0; right: 0; z-index: 100;
    background: rgba(247,245,240,0.95);
    backdrop-filter: blur(8px);
    border-bottom: 1px solid var(--border);
    padding: 0 3rem;
    height: 52px;
    display: flex; align-items: center; justify-content: space-between;
  }
  .nav-logo {
    font-family: 'Noto Serif SC', serif;
    font-size: 13px; letter-spacing: 0.12em;
    color: var(--accent); font-weight: 600;
    text-transform: uppercase;
  }
  .nav-links { display: flex; gap: 2.5rem; list-style: none; }
  .nav-links a {
    font-size: 12px; letter-spacing: 0.05em;
    color: var(--text3); text-decoration: none;
    transition: color 0.2s;
  }
  .nav-links a:hover { color: var(--text); }

  /* ── HERO ── */
  .hero {
    padding: 120px 3rem 80px;
    max-width: 900px; margin: 0 auto;
    border-bottom: 1px solid var(--border);
  }
  .hero-eyebrow {
    display: flex; align-items: center; gap: 1rem;
    margin-bottom: 2rem;
  }
  .eyebrow-line { width: 40px; height: 1px; background: var(--accent); }
  .eyebrow-text {
    font-size: 11px; letter-spacing: 0.16em;
    color: var(--accent); text-transform: uppercase; font-weight: 500;
  }
  .hero h1 {
    font-family: 'Noto Serif SC', serif;
    font-size: clamp(2rem, 5vw, 3.6rem);
    line-height: 1.25; font-weight: 700;
    color: var(--ink); margin-bottom: 1.5rem;
    letter-spacing: -0.01em;
  }
  .hero h1 em {
    font-style: normal; color: var(--accent);
    border-bottom: 2px solid var(--accent);
  }
  .hero-intro {
    font-size: 17px; color: var(--text2);
    max-width: 640px; line-height: 1.8;
    margin-bottom: 2.5rem;
  }
  .hero-tags { display: flex; gap: 0.6rem; flex-wrap: wrap; }
  .tag {
    font-size: 11px; letter-spacing: 0.04em;
    background: var(--bg4);
    color: var(--text2);
    border: 1px solid var(--border2);
    padding: 3px 12px; border-radius: 20px;
  }

  /* ── TWO-COL LAYOUT ── */
  .layout {
    max-width: 900px; margin: 0 auto;
    display: grid;
    grid-template-columns: 200px 1fr;
    gap: 0;
    align-items: start;
  }

  /* ── SIDEBAR TOC ── */
  .sidebar {
    padding: 3rem 1.5rem 3rem 0;
    position: sticky; top: 52px;
    border-right: 1px solid var(--border);
  }
  .toc-label {
    font-size: 10px; letter-spacing: 0.14em;
    color: var(--text3); text-transform: uppercase;
    margin-bottom: 1rem;
  }
  .toc-list { list-style: none; display: flex; flex-direction: column; gap: 2px; }
  .toc-list li { counter-increment: toc; }
  .toc-list a {
    display: flex; align-items: baseline; gap: 8px;
    font-size: 12px; color: var(--text3);
    text-decoration: none; padding: 4px 0;
    border-left: 2px solid transparent;
    padding-left: 8px; margin-left: -8px;
    transition: all 0.15s; line-height: 1.4;
  }
  .toc-list a::before {
    content: counter(toc, decimal-leading-zero);
    font-family: 'JetBrains Mono', monospace;
    font-size: 9px; color: var(--text3);
    flex-shrink: 0;
  }
  .toc-list a:hover {
    color: var(--accent);
    border-left-color: var(--accent);
  }

  /* ── ARTICLE ── */
  article {
    padding: 3rem 0 3rem 3rem;
    border-left: 1px solid var(--border);
    margin-left: -1px;
  }

  .section { margin-bottom: 4.5rem; }

  .section-header {
    display: flex; align-items: center; gap: 1rem;
    margin-bottom: 1.25rem;
  }
  .section-num {
    font-family: 'JetBrains Mono', monospace;
    font-size: 10px; color: var(--text3);
  }
  .section-rule { flex: 1; height: 1px; background: var(--border); }

  h2 {
    font-family: 'Noto Serif SC', serif;
    font-size: 1.7rem; font-weight: 700;
    color: var(--ink); margin-bottom: 1.25rem;
    scroll-margin-top: 68px; line-height: 1.35;
  }
  h3 {
    font-size: 1rem; font-weight: 500;
    color: var(--ink); margin: 2.5rem 0 0.9rem;
    display: flex; align-items: center; gap: 8px;
  }
  h3::before {
    content: '';
    display: inline-block;
    width: 16px; height: 2px;
    background: var(--accent);
    flex-shrink: 0;
  }
  p { margin-bottom: 1.15rem; color: var(--text); }

  /* ── CODE ── */
  pre {
    background: var(--code-bg);
    border-radius: 6px;
    padding: 1.5rem;
    overflow-x: auto;
    margin: 1.5rem 0;
    position: relative;
    border: 1px solid rgba(255,255,255,0.06);
  }
  .code-lang {
    position: absolute; top: 10px; right: 14px;
    font-family: 'JetBrains Mono', monospace;
    font-size: 10px; color: rgba(255,255,255,0.2);
    letter-spacing: 0.08em;
  }
  code {
    font-family: 'JetBrains Mono', monospace;
    font-size: 13px; line-height: 1.75;
    color: var(--code-text);
  }
  p code, li code {
    background: var(--bg4);
    color: var(--accent);
    padding: 1px 6px; border-radius: 3px;
    font-size: 13px;
  }
  .kw  { color: #c792ea; }
  .str { color: #c3e88d; }
  .cm  { color: #546e7a; font-style: italic; }
  .fn  { color: #82aaff; }
  .prop{ color: #f07178; }
  .val { color: #ffcb6b; }
  .num { color: #f78c6c; }
  .tag-h { color: #89ddff; }
  .attr { color: #ffcb6b; }

  /* ── CALLOUT ── */
  .callout {
    padding: 1.25rem 1.5rem;
    margin: 2rem 0;
    border-radius: 4px;
    border-left: 3px solid var(--accent2);
    background: rgba(42,122,90,0.05);
  }
  .callout.amber {
    border-color: #b87c2a;
    background: rgba(184,124,42,0.05);
  }
  .callout.blue {
    border-color: var(--accent3);
    background: rgba(42,74,138,0.05);
  }
  .callout.red {
    border-color: #b83030;
    background: rgba(184,48,48,0.05);
  }
  .callout-title {
    font-size: 11px; letter-spacing: 0.1em;
    text-transform: uppercase; font-weight: 500;
    margin-bottom: 0.5rem;
    color: var(--accent2);
  }
  .callout.amber .callout-title { color: #b87c2a; }
  .callout.blue .callout-title { color: var(--accent3); }
  .callout.red .callout-title { color: #b83030; }
  .callout p { margin: 0; font-size: 14px; color: var(--text2); line-height: 1.7; }

  /* ── COMPARISON TABLE ── */
  .cmp-table { width: 100%; border-collapse: collapse; margin: 1.5rem 0; font-size: 13px; }
  .cmp-table th {
    text-align: left; padding: 10px 14px;
    font-size: 10px; letter-spacing: 0.08em;
    text-transform: uppercase; color: var(--text3);
    border-bottom: 2px solid var(--border2);
    font-weight: 500;
  }
  .cmp-table td {
    padding: 10px 14px;
    border-bottom: 1px solid var(--border);
    color: var(--text2); vertical-align: top;
    line-height: 1.6;
  }
  .cmp-table tr:last-child td { border-bottom: none; }
  .cmp-table td:first-child { color: var(--ink); font-weight: 400; }
  .cmp-table tr:hover td { background: var(--bg3); }

  /* ── BADGE ── */
  .badge {
    display: inline-block; font-size: 10px;
    padding: 2px 8px; border-radius: 10px;
    margin-left: 6px; vertical-align: middle;
    font-weight: 500;
  }
  .badge-r { background: rgba(184,92,42,0.12); color: var(--accent); }
  .badge-g { background: rgba(42,122,90,0.12); color: var(--accent2); }

  /* ── STEPS ── */
  .steps { margin: 1.5rem 0; display: flex; flex-direction: column; }
  .step {
    display: flex; gap: 1.25rem;
    padding: 1.25rem 0;
    border-bottom: 1px solid var(--border);
  }
  .step:last-child { border-bottom: none; }
  .step-num {
    flex-shrink: 0; width: 30px; height: 30px;
    border: 1.5px solid var(--border2); border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-family: 'JetBrains Mono', monospace;
    font-size: 11px; color: var(--accent);
    margin-top: 1px;
  }
  .step-body h4 { font-size: 14px; font-weight: 500; color: var(--ink); margin-bottom: 4px; }
  .step-body p { font-size: 13px; color: var(--text2); margin: 0; line-height: 1.65; }

  /* ── THREE LEVELS VISUAL ── */
  .levels {
    margin: 2rem 0;
    display: flex; flex-direction: column; gap: 0;
    border: 1px solid var(--border2);
    border-radius: 6px; overflow: hidden;
  }
  .level {
    display: grid; grid-template-columns: 36px 1fr auto;
    align-items: center; gap: 1rem;
    padding: 1rem 1.25rem;
    border-bottom: 1px solid var(--border);
    background: var(--bg2);
  }
  .level:last-child { border-bottom: none; }
  .level:nth-child(1) { background: rgba(184,92,42,0.04); }
  .level:nth-child(2) { background: rgba(42,122,90,0.04); }
  .level:nth-child(3) { background: rgba(42,74,138,0.04); }
  .level-icon {
    width: 36px; height: 36px; border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-size: 14px; flex-shrink: 0;
  }
  .level:nth-child(1) .level-icon { background: rgba(184,92,42,0.12); }
  .level:nth-child(2) .level-icon { background: rgba(42,122,90,0.12); }
  .level:nth-child(3) .level-icon { background: rgba(42,74,138,0.12); }
  .level-body h4 { font-size: 14px; font-weight: 500; color: var(--ink); margin-bottom: 2px; }
  .level-body p { font-size: 12px; color: var(--text2); margin: 0; line-height: 1.5; }
  .level-meta {
    text-align: right; flex-shrink: 0;
  }
  .level-meta span {
    display: block; font-family: 'JetBrains Mono', monospace;
    font-size: 11px; color: var(--text3);
  }
  .level-meta strong {
    display: block; font-size: 12px;
    font-weight: 500;
  }
  .level:nth-child(1) .level-meta strong { color: var(--accent); }
  .level:nth-child(2) .level-meta strong { color: var(--accent2); }
  .level:nth-child(3) .level-meta strong { color: var(--accent3); }

  /* ── SKILL ANATOMY ── */
  .file-tree {
    background: var(--code-bg);
    border-radius: 6px;
    padding: 1.5rem;
    margin: 1.5rem 0;
    font-family: 'JetBrains Mono', monospace;
    font-size: 13px; line-height: 2;
  }
  .ft-dir  { color: #82aaff; }
  .ft-file { color: #c3e88d; }
  .ft-desc { color: #546e7a; }
  .ft-req  { color: #f78c6c; }

  /* ── DIVIDER ── */
  .divider {
    height: 1px; background: var(--border);
    margin: 4rem 0; position: relative;
  }
  .divider::after {
    content: '§';
    position: absolute; top: -11px; left: 50%;
    transform: translateX(-50%);
    background: var(--bg);
    padding: 0 16px;
    color: var(--text3); font-size: 13px;
    font-family: 'Noto Serif SC', serif;
  }

  /* ── HIGHLIGHT BOX ── */
  .hbox {
    background: var(--bg2);
    border: 1px solid var(--border2);
    border-top: 3px solid var(--accent);
    border-radius: 4px;
    padding: 1.5rem 1.75rem;
    margin: 2rem 0;
  }
  .hbox h4 {
    font-family: 'Noto Serif SC', serif;
    font-size: 1rem; color: var(--ink);
    margin-bottom: 0.75rem;
  }
  .hbox ul { list-style: none; display: flex; flex-direction: column; gap: 0.4rem; }
  .hbox li {
    font-size: 13.5px; color: var(--text2);
    padding-left: 1.2rem; position: relative;
    line-height: 1.65;
  }
  .hbox li::before {
    content: '›';
    position: absolute; left: 0;
    color: var(--accent); font-weight: 700;
  }

  /* ── FOOTER ── */
  footer {
    border-top: 1px solid var(--border);
    padding: 3rem;
    text-align: center;
    color: var(--text3); font-size: 12px;
    max-width: 900px; margin: 0 auto;
  }

  /* ── PLATFORM LAYERS ── */
  .platform-layers {
    margin: 2rem 0; display: flex; flex-direction: column; gap: 8px;
  }
  .p-layer {
    border: 1px solid var(--border);
    border-radius: 4px; padding: 1rem 1.25rem;
    background: var(--bg2);
    display: flex; align-items: center; gap: 1rem;
  }
  .p-layer-label {
    font-size: 10px; letter-spacing: 0.1em;
    text-transform: uppercase; font-weight: 500;
    min-width: 100px; color: var(--text3);
  }
  .p-layer-content {
    display: flex; gap: 8px; flex-wrap: wrap;
  }
  .p-chip {
    font-size: 12px; padding: 3px 12px;
    border-radius: 3px; border: 1px solid var(--border2);
    color: var(--text2); background: var(--bg3);
  }

  /* ── RESPONSIVE ── */
  @media (max-width: 700px) {
    .layout { grid-template-columns: 1fr; }
    .sidebar { display: none; }
    article { padding: 2rem 0; border-left: none; }
    nav { padding: 0 1.5rem; }
    .nav-links { display: none; }
    .hero { padding: 80px 1.5rem 3rem; }
    footer { padding: 2rem 1.5rem; }
  }
</style>
</head>
<body>

<nav>
  <div class="nav-logo">Skill Routing System</div>
  <ul class="nav-links">
    <li><a href="#what">是什么</a></li>
    <li><a href="#three-levels">三级加载</a></li>
    <li><a href="#skillmd">SKILL.md</a></li>
    <li><a href="#trigger">触发机制</a></li>
    <li><a href="#platform">平台实现</a></li>
    <li><a href="#upload">用户上传</a></li>
  </ul>
</nav>

<!-- ═══ HERO ═══ -->
<header class="hero">
  <div class="hero-eyebrow">
    <div class="eyebrow-line"></div>
    <span class="eyebrow-text">深度技术解析 · Agent Design Pattern</span>
  </div>
  <h1>动态指令路由：<br>给大模型的<em>技能操作手册</em>体系</h1>
  <p class="hero-intro">
    这不是 Function Calling，也不是 RAG。这是一套完全不同的 Agent 扩展范式——把专业领域的操作指南以 Markdown 文件的形式组织起来，在运行时动态注入模型上下文，让模型「读完手册后自己去做事」。
  </p>
  <div class="hero-tags">
    <span class="tag">Skill Routing</span>
    <span class="tag">Dynamic Context Injection</span>
    <span class="tag">SKILL.md Protocol</span>
    <span class="tag">Agent Platform Design</span>
    <span class="tag">Prompt Engineering</span>
  </div>
</header>

<!-- ═══ BODY ═══ -->
<div class="layout">

  <!-- SIDEBAR -->
  <aside class="sidebar">
    <p class="toc-label">目录</p>
    <ol class="toc-list">
      <li><a href="#what">两种范式的根本区别</a></li>
      <li><a href="#three-levels">三级加载机制</a></li>
      <li><a href="#skillmd">SKILL.md 文件规范</a></li>
      <li><a href="#writing">指令编写模式</a></li>
      <li><a href="#trigger">触发机制深解</a></li>
      <li><a href="#platform">平台路由实现</a></li>
      <li><a href="#upload">用户上传 Skill</a></li>
      <li><a href="#optimize">描述词优化</a></li>
    </ol>
  </aside>

  <!-- ARTICLE -->
  <article>

    <!-- ═══ 1. 两种范式 ═══ -->
    <section class="section" id="what">
      <div class="section-header">
        <span class="section-num">01</span>
        <div class="section-rule"></div>
      </div>
      <h2>两种范式的根本区别</h2>

      <p>在讨论这套体系之前，必须先厘清一个极容易混淆的概念。Agent 扩展能力的主流方式有两种，它们的工作方式截然不同：</p>

      <table class="cmp-table">
        <thead>
          <tr>
            <th>维度</th>
            <th>工具调用范式（Tool Calling）</th>
            <th>指令路由范式（Skill Routing）<span class="badge badge-r">本文主角</span></th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>Skill 的本质</td>
            <td>可执行的外部函数，有 JSON Schema</td>
            <td>给模型读的操作手册，是 Markdown 文件</td>
          </tr>
          <tr>
            <td>触发方式</td>
            <td>模型输出结构化 tool_use 请求</td>
            <td>模型匹配描述后，将文件内容加载进上下文</td>
          </tr>
          <tr>
            <td>执行者</td>
            <td>平台 / 服务器代码</td>
            <td>模型自己，按照手册步骤行事</td>
          </tr>
          <tr>
            <td>扩展的是</td>
            <td>模型能访问的外部资源和能力</td>
            <td>模型完成复杂任务的方式和专业深度</td>
          </tr>
          <tr>
            <td>典型用途</td>
            <td>查天气、调 API、操作数据库</td>
            <td>生成报告、执行专业流程、多步骤任务编排</td>
          </tr>
        </tbody>
      </table>

      <p>指令路由范式的核心洞见是：<strong>模型最大的瓶颈不是缺少外部工具，而是缺少处理特定领域任务的专业指导</strong>。一个会使用代码执行工具的模型，不一定知道怎样构建一份合格的数据分析报告；一个能搜索互联网的模型，不一定知道撰写技术文档的最佳实践。Skill Routing 解决的正是这个问题。</p>

      <div class="callout blue">
        <div class="callout-title">一句话定义</div>
        <p>Skill = 一份领域专家写给模型看的「任务操作手册」，在运行时按需加载进模型上下文，引导模型用专业方式完成特定类型的任务。</p>
      </div>
    </section>

    <div class="divider"></div>

    <!-- ═══ 2. 三级加载 ═══ -->
    <section class="section" id="three-levels">
      <div class="section-header">
        <span class="section-num">02</span>
        <div class="section-rule"></div>
      </div>
      <h2>三级加载机制</h2>

      <p>这套体系的架构核心是「渐进式上下文加载」。不是把所有 Skill 的完整内容都塞进每次对话，而是分三个层次按需加载，在上下文预算和能力覆盖之间取得最优平衡：</p>

      <div class="levels">
        <div class="level">
          <div class="level-icon">①</div>
          <div class="level-body">
            <h4>元数据层（Metadata）</h4>
            <p>只有 <code>name</code> 和 <code>description</code> 两个字段，始终存在于模型上下文。这是模型判断「该不该用某个 Skill」的唯一依据。所有 Skill 的元数据以列表形式注入，让模型知道自己有哪些可用技能。</p>
          </div>
          <div class="level-meta">
            <span>始终加载</span>
            <strong>~100 词</strong>
          </div>
        </div>
        <div class="level">
          <div class="level-icon">②</div>
          <div class="level-body">
            <h4>指令正文层（SKILL.md Body）</h4>
            <p>当模型判断当前任务匹配某个 Skill 时，将该 Skill 的完整 Markdown 指令文件加载进上下文。这是模型执行任务时的操作指南，包含步骤、格式要求、示例、注意事项等。</p>
          </div>
          <div class="level-meta">
            <span>按需加载</span>
            <strong>&lt; 500 行</strong>
          </div>
        </div>
        <div class="level">
          <div class="level-icon">③</div>
          <div class="level-body">
            <h4>捆绑资源层（Bundled Resources）</h4>
            <p>SKILL.md 中引用的附加资源：可执行脚本（scripts/）、参考文档（references/）、模板文件（assets/）。由模型在执行过程中按照指令主动调取，无需预先全部加载。容量不限。</p>
          </div>
          <div class="level-meta">
            <span>执行中调取</span>
            <strong>不限容量</strong>
          </div>
        </div>
      </div>

      <p>三级机制的精妙在于：无论平台注册了多少个 Skill，对每次对话的上下文消耗都是可控的。只有真正被激活的 Skill 才会完整加载，其余全部以轻量元数据存在。</p>

      <div class="callout amber">
        <div class="callout-title">设计取舍</div>
        <p>SKILL.md 正文建议控制在 500 行以内。如果一个 Skill 过于复杂，应当将细节拆分到 references/ 目录的子文档中，并在 SKILL.md 里提供清晰的引用指引，而不是在单文件中无限扩张。</p>
      </div>
    </section>

    <div class="divider"></div>

    <!-- ═══ 3. SKILL.md 规范 ═══ -->
    <section class="section" id="skillmd">
      <div class="section-header">
        <span class="section-num">03</span>
        <div class="section-rule"></div>
      </div>
      <h2>SKILL.md 文件规范</h2>

      <p>每个 Skill 是一个独立目录，以 <code>SKILL.md</code> 为核心，可按需附带资源文件。目录结构如下：</p>

      <div class="file-tree">
        <div><span class="ft-dir">my-skill/</span></div>
        <div>&nbsp;&nbsp;<span class="ft-file">SKILL.md</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span class="ft-req">← 必须</span></div>
        <div>&nbsp;&nbsp;<span class="ft-dir">scripts/</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span class="ft-desc">← 可执行代码，避免重复造轮子</span></div>
        <div>&nbsp;&nbsp;&nbsp;&nbsp;<span class="ft-file">build_report.py</span></div>
        <div>&nbsp;&nbsp;&nbsp;&nbsp;<span class="ft-file">validate_schema.js</span></div>
        <div>&nbsp;&nbsp;<span class="ft-dir">references/</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span class="ft-desc">← 按需读入的参考文档</span></div>
        <div>&nbsp;&nbsp;&nbsp;&nbsp;<span class="ft-file">aws.md</span></div>
        <div>&nbsp;&nbsp;&nbsp;&nbsp;<span class="ft-file">gcp.md</span></div>
        <div>&nbsp;&nbsp;<span class="ft-dir">assets/</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<span class="ft-desc">← 模板、字体、图标等输出素材</span></div>
        <div>&nbsp;&nbsp;&nbsp;&nbsp;<span class="ft-file">report_template.docx</span></div>
      </div>

      <h3>SKILL.md 文件结构</h3>

      <p>文件由两部分构成：YAML 前置元数据（frontmatter）和 Markdown 指令正文。</p>

      <pre><code><span class="tag-h">---</span>
<span class="attr">name</span>: <span class="str">quarterly-report-generator</span>
<span class="attr">description</span>: <span class="str">|
  生成季度业务分析报告，包含数据可视化、趋势分析和管理层摘要。
  当用户提到季报、Q1/Q2/Q3/Q4报告、业务回顾、数据汇总成报告、
  需要把数据整理成正式文档时，使用此 Skill。即使用户只是说"帮
  我整理一下这些数据"而上传了CSV文件，也应考虑激活此 Skill。</span>
<span class="attr">compatibility</span>:
  <span class="attr">tools</span>: [<span class="str">code_execution</span>, <span class="str">file_read</span>]   <span class="cm"># 可选，说明所需工具</span>
<span class="tag-h">---</span>

<span class="cm"># 此处是 Markdown 正文，即模型读到的操作指南</span>

<span class="cm">## 输入处理</span>
接收用户上传的数据文件（CSV/Excel/JSON）。
若文件编码异常，使用 scripts/detect_encoding.py 预处理。

<span class="cm">## 执行步骤</span>
1. 读取并清洗数据，记录缺失字段和异常值
2. 调用 scripts/build_charts.py 生成图表
3. 按照下方模板结构撰写报告正文
4. 使用 assets/report_template.docx 输出最终文件

<span class="cm">## 报告结构模板</span>
始终遵循此结构：
- 执行摘要（3-5句话，面向管理层）
- 核心指标（表格，含环比变化）
- 趋势分析（结合图表解读）
- 下季度建议（具体可操作的3条）

<span class="cm">## 参考文档</span>
不同数据来源的字段映射见 references/ 目录：
- Salesforce 导出数据 → 读取 references/salesforce-schema.md
- Google Analytics 导出 → 读取 references/ga4-schema.md</code><div class="code-lang">SKILL.md</div></pre>

      <h3>frontmatter 字段说明</h3>

      <table class="cmp-table">
        <thead>
          <tr><th>字段</th><th>必须</th><th>说明</th></tr>
        </thead>
        <tbody>
          <tr><td><code>name</code></td><td>✓</td><td>Skill 唯一标识符，小写加连字符，用于路由系统内部索引</td></tr>
          <tr><td><code>description</code></td><td>✓</td><td>模型判断是否激活 Skill 的核心依据，详见第五节</td></tr>
          <tr><td><code>compatibility</code></td><td>—</td><td>声明所需工具或运行环境，供平台做可用性检查</td></tr>
          <tr><td><code>version</code></td><td>—</td><td>语义版本号，用于平台版本管理和回滚</td></tr>
          <tr><td><code>author</code></td><td>—</td><td>创建者信息，供 Skill Marketplace 使用</td></tr>
        </tbody>
      </table>
    </section>

    <div class="divider"></div>

    <!-- ═══ 4. 指令编写模式 ═══ -->
    <section class="section" id="writing">
      <div class="section-header">
        <span class="section-num">04</span>
        <div class="section-rule"></div>
      </div>
      <h2>指令正文的编写模式</h2>

      <p>SKILL.md 的正文不是写给工程师看的技术文档，它是写给模型看的操作手册。如何让模型读完之后能高质量地完成任务，是这里最关键的工程问题。</p>

      <h3>原则一：解释「为什么」比下命令更有效</h3>

      <p>模型不是执行脚本的解释器，它是一个有推理能力的智能体。当指令说明背后的原因，模型能更灵活地应对边缘情况，而不是机械地套用规则。</p>

      <pre><code><span class="cm">// ❌ 命令式，脆弱，遇到变体就失效</span>
报告标题必须使用 H1 格式，不得使用其他格式。

<span class="cm">// ✅ 解释原因，模型能举一反三</span>
报告的标题层级应保持一致性（通常用 H1 作顶层），
因为最终文档会被转换为 PDF，层级混乱会导致目录生成错误。</code><div class="code-lang">writing-style</div></pre>

      <h3>原则二：用示例传达格式意图</h3>

      <p>模式匹配是大模型的强项。与其用文字描述格式规则，不如直接给出输入 → 输出的示例：</p>

      <pre><code><span class="cm">## 提交信息格式示例</span>

<span class="cm">**示例 1：**</span>
输入：新增了用 JWT 做用户认证的功能
输出：feat(auth): implement JWT-based user authentication

<span class="cm">**示例 2：**</span>
输入：修了登录页面在 Safari 上闪烁的问题
输出：fix(ui): resolve login page flicker on Safari

<span class="cm"># 格式规律：type(scope): lowercase description
# 模型通过示例自行推断，无需逐条列出规则</span></code><div class="code-lang">examples-pattern</div></pre>

      <h3>原则三：脚本化重复劳动</h3>

      <p>如果测试运行中发现模型在每次执行时都独立编写同一段辅助代码（比如每个 eval 都写了 <code>create_chart.py</code>），这是明确信号：应该把这段代码写入 <code>scripts/</code> 目录，并在 SKILL.md 里告知模型直接调用，避免每次重新发明轮子。</p>

      <h3>原则四：大型参考文档的组织方式</h3>

      <p>当一个 Skill 需要覆盖多个子域（例如云部署支持 AWS / GCP / Azure），不要把所有内容堆在 SKILL.md 里，而是分文件组织，在主文件中明确指引何时读哪个：</p>

      <pre><code><span class="cm">## 部署目标选择</span>
根据用户指定的云平台，读取对应的参考文档后再继续：
- AWS → 读取 references/aws.md（含 IAM 权限配置和 VPC 网络设置）
- GCP → 读取 references/gcp.md（含 Service Account 和 Cloud Run 配置）
- Azure → 读取 references/azure.md（含 AD 集成和 ARM 模板）

若用户未指定，询问后再继续。不要同时加载多份文档。</code><div class="code-lang">domain-routing</div></pre>

      <div class="callout">
        <div class="callout-title">渐进式披露原则</div>
        <p>对于超过 300 行的参考文档，在文档头部提供一个简短目录，让模型能快速定位需要的章节，而不必通读全文。这与写给人类读者的长文档最佳实践一致。</p>
      </div>
    </section>

    <div class="divider"></div>

    <!-- ═══ 5. 触发机制 ═══ -->
    <section class="section" id="trigger">
      <div class="section-header">
        <span class="section-num">05</span>
        <div class="section-rule"></div>
      </div>
      <h2>触发机制深度解析</h2>

      <p>整套体系中最微妙、也最影响实际效果的部分，就是 <code>description</code> 字段。它是模型决定「要不要激活这个 Skill」的唯一依据，其质量直接决定系统的可用性。</p>

      <h3>触发的底层工作原理</h3>

      <p>系统运行时，所有可用 Skill 的元数据（name + description）会以列表形式注入 System Prompt，形如：</p>

      <pre><code><span class="cm">// System Prompt 中的 available_skills 部分（示意）</span>

你有以下可用技能，在任务需要时请主动调用：

&lt;available_skills&gt;
  &lt;skill name=<span class="str">"quarterly-report-generator"</span>&gt;
    生成季度业务分析报告，包含数据可视化、趋势分析和管理层摘要。
    当用户提到季报、Q1/Q2/Q3/Q4报告、业务回顾、数据汇总成报告时使用...
  &lt;/skill&gt;
  &lt;skill name=<span class="str">"code-review-assistant"</span>&gt;
    执行全面的代码审查，涵盖安全漏洞、性能问题、代码规范...
  &lt;/skill&gt;
  <span class="cm">// ... 更多 Skill 元数据</span>
&lt;/available_skills&gt;

当前用户消息：<span class="str">"帮我把上个季度的销售数据整理成报告"</span>

<span class="cm">// 模型读取元数据，判断 quarterly-report-generator 匹配
// 平台加载对应 SKILL.md 完整内容，注入上下文
// 模型按照 SKILL.md 指令执行任务</span></code><div class="code-lang">trigger-mechanism</div></pre>

      <h3>写好 description 的三个维度</h3>

      <div class="hbox">
        <h4>有效 description 的结构模板</h4>
        <ul>
          <li><strong>是什么（What）：</strong>Skill 的能力摘要，一句话说清楚能做什么、产出什么</li>
          <li><strong>何时用（When）：</strong>列举触发场景，用「当用户...时」的句式，覆盖不同说法（正式 / 口语 / 隐含需求）</li>
          <li><strong>何时不用（When NOT）：</strong>负例约束，避免与相似 Skill 产生混淆或误触发</li>
        </ul>
      </div>

      <pre><code><span class="cm">// ❌ 过于简短，触发率低，且无法区分竞争 Skill</span>
<span class="attr">description</span>: <span class="str">"生成报告"</span>

<span class="cm">// ✅ 完整的三维描述</span>
<span class="attr">description</span>: <span class="str">|
  将原始数据（CSV/Excel/JSON）转化为结构化的季度业务分析报告，
  包含图表、趋势分析和管理层摘要，最终以 Word/PDF 格式输出。

  触发场景：用户提到季报、月报、Q1-Q4 报告、业务复盘、数据整理
  成文档、"帮我把这些数字做成报告"，或上传了数据文件并希望输出
  正式报告的任何情形。即使用户没有明确说"报告"，只要意图是把
  数据转化为可分享的正式文档，都应激活此 Skill。

  不适用：数据探索分析（用 data-explorer Skill）、实时数据大屏
  （用 dashboard Skill）、单纯的数据清洗（无需报告输出时）。</span></code><div class="code-lang">description-best-practice</div></pre>

      <h3>「欠触发」问题与反制策略</h3>

      <p>在实践中，模型普遍存在「欠触发」倾向：它倾向于自己直接回答，而不去查询是否有更合适的 Skill。对抗这一倾向的策略是在 description 中适当添加「主动推荐」的语气：</p>

      <pre><code><span class="cm">// 在 description 末尾添加主动推荐语</span>
<span class="str">
  ...即使用户只是模糊地说"帮我整理一下"而没有明确要求格式，
  只要上下文涉及数据汇报，也应主动考虑激活此 Skill，而不是
  仅仅给出文字分析。
</span></code><div class="code-lang">trigger-push</div></pre>

      <div class="callout red">
        <div class="callout-title">重要：description 和 SKILL.md 正文的分工</div>
        <p>所有「何时使用」的信息只应放在 description（frontmatter）中，不要放在 SKILL.md 正文里。正文是任务执行手册，不是触发判断依据。模型在读取 SKILL.md 之前，只能看到 description——正文里写的触发条件永远不会被读到。</p>
      </div>
    </section>

    <div class="divider"></div>

    <!-- ═══ 6. 平台实现 ═══ -->
    <section class="section" id="platform">
      <div class="section-header">
        <span class="section-num">06</span>
        <div class="section-rule"></div>
      </div>
      <h2>平台路由系统实现</h2>

      <p>在自己的 Agent 平台上实现这套体系，核心工作是构建一个「Skill 路由层」，负责管理元数据注入、响应 Skill 加载请求、维护上下文预算。以下是完整的实现蓝图。</p>

      <h3>平台整体分层</h3>

      <div class="platform-layers">
        <div class="p-layer">
          <div class="p-layer-label">用户层</div>
          <div class="p-layer-content">
            <span class="p-chip">对话界面</span>
            <span class="p-chip">Skill 管理 UI</span>
            <span class="p-chip">Skill Marketplace</span>
          </div>
        </div>
        <div class="p-layer">
          <div class="p-layer-label">路由层</div>
          <div class="p-layer-content">
            <span class="p-chip">Skill Registry</span>
            <span class="p-chip">元数据注入器</span>
            <span class="p-chip">上下文预算管理</span>
            <span class="p-chip">SKILL.md 加载器</span>
          </div>
        </div>
        <div class="p-layer">
          <div class="p-layer-label">模型层</div>
          <div class="p-layer-content">
            <span class="p-chip">System Prompt 构建</span>
            <span class="p-chip">LLM API Gateway</span>
            <span class="p-chip">响应解析器</span>
          </div>
        </div>
        <div class="p-layer">
          <div class="p-layer-label">存储层</div>
          <div class="p-layer-content">
            <span class="p-chip">Skill 文件存储（S3/本地）</span>
            <span class="p-chip">元数据数据库</span>
            <span class="p-chip">版本控制</span>
            <span class="p-chip">向量索引</span>
          </div>
        </div>
      </div>

      <h3>Skill Registry 核心接口</h3>

      <pre><code><span class="kw">class</span> <span class="fn">SkillRegistry</span> {
  <span class="cm">/**
   * 获取所有元数据，用于注入 System Prompt
   * 这个列表始终在模型上下文中
   */</span>
  <span class="kw">async</span> <span class="fn">getAllMetadata</span>(userId): Promise&lt;SkillMeta[]&gt; {
    <span class="kw">return</span> db.query(<span class="str">`
      SELECT name, description 
      FROM skills 
      WHERE (owner_id = $1 OR visibility = 'public')
        AND is_active = true
      ORDER BY usage_count DESC
    `</span>, [userId]);
  }

  <span class="cm">/**
   * 加载完整 SKILL.md 内容
   * 在模型决定激活某 Skill 时调用
   */</span>
  <span class="kw">async</span> <span class="fn">loadSkillContent</span>(skillName: string): Promise&lt;SkillContent&gt; {
    <span class="kw">const</span> skill = <span class="kw">await</span> db.skills.<span class="fn">findByName</span>(skillName);
    <span class="kw">const</span> markdown = <span class="kw">await</span> storage.<span class="fn">readFile</span>(<span class="str">`${skill.path}/SKILL.md`</span>);
    <span class="kw">const</span> resources = <span class="kw">await</span> storage.<span class="fn">listDir</span>(<span class="str">`${skill.path}/`</span>);
    <span class="kw">return</span> { markdown, resources, skillPath: skill.path };
  }
}</code><div class="code-lang">skill-registry.ts</div></pre>

      <h3>System Prompt 构建器</h3>

      <pre><code><span class="kw">async function</span> <span class="fn">buildSystemPrompt</span>(userId: string, basePrompt: string) {
  <span class="cm">// 1. 获取用户可用的所有 Skill 元数据</span>
  <span class="kw">const</span> skills = <span class="kw">await</span> registry.<span class="fn">getAllMetadata</span>(userId);

  <span class="cm">// 2. 构建 available_skills 块注入 System Prompt</span>
  <span class="kw">const</span> skillsBlock = skills.<span class="fn">map</span>(s => <span class="str">`
  &lt;skill name="${s.name}"&gt;
    ${s.description}
  &lt;/skill&gt;`</span>).<span class="fn">join</span>(<span class="str">'\n'</span>);

  <span class="kw">return</span> <span class="str">`${basePrompt}

&lt;available_skills&gt;
当你判断当前任务适合使用某个技能时，请先声明你要使用的技能名称，
格式：&lt;use_skill name="skill-name" /&gt;
系统会自动加载该技能的完整操作手册到你的上下文中。
${skillsBlock}
&lt;/available_skills&gt;`</span>;
}

<span class="cm">// 3. 检测模型响应中的 use_skill 声明</span>
<span class="kw">function</span> <span class="fn">detectSkillActivation</span>(response: string): string | <span class="kw">null</span> {
  <span class="kw">const</span> match = response.<span class="fn">match</span>(<span class="str">/&lt;use_skill name="([^"]+)"/</span>);
  <span class="kw">return</span> match ? match[<span class="num">1</span>] : <span class="kw">null</span>;
}

<span class="cm">// 4. 激活 Skill：将 SKILL.md 注入并继续对话</span>
<span class="kw">async function</span> <span class="fn">activateSkill</span>(skillName: string, messages: Message[]) {
  <span class="kw">const</span> { markdown, skillPath } = <span class="kw">await</span> registry.<span class="fn">loadSkillContent</span>(skillName);

  <span class="cm">// 把 SKILL.md 内容作为 tool_result 或 assistant 注入</span>
  messages.<span class="fn">push</span>({
    role: <span class="str">'user'</span>,
    content: <span class="str">`[Skill Loaded: ${skillName}]\n\n${markdown}\n\n---\n请按照上述操作手册继续完成任务。技能资源路径：${skillPath}`</span>
  });

  <span class="kw">return</span> messages;
}</code><div class="code-lang">system-prompt-builder.ts</div></pre>

      <h3>完整的对话处理循环</h3>

      <div class="steps">
        <div class="step">
          <div class="step-num">01</div>
          <div class="step-body">
            <h4>构建 System Prompt，注入所有元数据</h4>
            <p>将用户可用 Skill 的 name + description 列表注入 System Prompt，作为本次对话的初始上下文。</p>
          </div>
        </div>
        <div class="step">
          <div class="step-num">02</div>
          <div class="step-body">
            <h4>模型第一次响应：判断是否激活 Skill</h4>
            <p>模型读取元数据列表后，决定当前任务是否匹配某个 Skill。如果匹配，输出 <code>&lt;use_skill name="..." /&gt;</code> 声明。</p>
          </div>
        </div>
        <div class="step">
          <div class="step-num">03</div>
          <div class="step-body">
            <h4>平台检测声明，加载 SKILL.md</h4>
            <p>路由层解析模型响应，检测到 use_skill 声明后，从存储中读取完整的 SKILL.md 文件内容，注入对话上下文。</p>
          </div>
        </div>
        <div class="step">
          <div class="step-num">04</div>
          <div class="step-body">
            <h4>模型第二次响应：按手册执行任务</h4>
            <p>模型现在能看到完整的操作手册，按照其中的步骤、格式要求和引用资源完成任务。如需捆绑资源，会主动发出读取请求。</p>
          </div>
        </div>
        <div class="step">
          <div class="step-num">05</div>
          <div class="step-body">
            <h4>资源按需调取</h4>
            <p>模型在执行过程中若需要 references/ 中的参考文档或 scripts/ 中的脚本，平台响应读取请求，将对应文件内容追加到上下文。</p>
          </div>
        </div>
      </div>
    </section>

    <div class="divider"></div>

    <!-- ═══ 7. 用户上传 ═══ -->
    <section class="section" id="upload">
      <div class="section-header">
        <span class="section-num">07</span>
        <div class="section-rule"></div>
      </div>
      <h2>支持用户上传 Skill 的平台设计</h2>

      <p>让用户能够自定义并上传 Skill，是这套体系真正爆发价值的关键。用户最了解自己领域的操作规范，他们创建的 Skill 往往比平台预置的更贴合实际需求。</p>

      <h3>用户上传入口：三种模式</h3>

      <pre><code><span class="cm">// 模式一：直接上传 .skill 包（zip 格式，含 SKILL.md + 资源）</span>
POST /api/skills/upload
Content-Type: multipart/form-data
{ file: skill-package.skill, visibility: "private" }

<span class="cm">// 模式二：在线编辑器直接编写 SKILL.md</span>
POST /api/skills/create
{
  <span class="prop">"name"</span>: <span class="str">"my-custom-skill"</span>,
  <span class="prop">"markdown"</span>: <span class="str">"---\nname: ...\ndescription: ...\n---\n\n..."</span>,
  <span class="prop">"visibility"</span>: <span class="str">"team"</span>
}

<span class="cm">// 模式三：从 Git 仓库同步（企业版）</span>
POST /api/skills/sync
{
  <span class="prop">"repo_url"</span>: <span class="str">"https://github.com/myorg/skills-repo"</span>,
  <span class="prop">"branch"</span>: <span class="str">"main"</span>,
  <span class="prop">"skill_dirs"</span>: [<span class="str">"skills/"</span>]
}</code><div class="code-lang">upload-api</div></pre>

      <h3>Skill 上传后的验证流程</h3>

      <div class="steps">
        <div class="step">
          <div class="step-num">01</div>
          <div class="step-body">
            <h4>结构校验</h4>
            <p>检查是否存在 SKILL.md，YAML frontmatter 是否合法，必填字段 name 和 description 是否存在。</p>
          </div>
        </div>
        <div class="step">
          <div class="step-num">02</div>
          <div class="step-body">
            <h4>Description 质量评分</h4>
            <p>用一个轻量模型评估 description 的触发覆盖度——是否包含触发场景描述、是否有负例约束、长度是否合适（建议 50~300 词）。评分不足时给出改进建议。</p>
          </div>
        </div>
        <div class="step">
          <div class="step-num">03</div>
          <div class="step-body">
            <h4>安全审查</h4>
            <p>扫描正文内容，确认不包含恶意提示词注入、不试图覆盖 System Prompt 的安全策略、捆绑脚本需经代码安全扫描。</p>
          </div>
        </div>
        <div class="step">
          <div class="step-num">04</div>
          <div class="step-body">
            <h4>沙箱测试运行</h4>
            <p>使用用户提供的（或自动生成的）测试提示词，在沙箱环境中运行一次，确认 Skill 能被正常激活和执行，生成预览结果供用户确认。</p>
          </div>
        </div>
        <div class="step">
          <div class="step-num">05</div>
          <div class="step-body">
            <h4>注册入库</h4>
            <p>将 SKILL.md 存入文件存储，元数据写入数据库，同时对 description 文本做向量化，写入向量索引，用于规模化场景下的语义检索。</p>
          </div>
        </div>
      </div>

      <h3>数据库 Schema</h3>

      <pre><code><span class="kw">CREATE TABLE</span> skills (
  id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name         VARCHAR(100) NOT NULL UNIQUE,
  display_name VARCHAR(200),

  <span class="cm">-- 元数据层（始终在内存中，用于注入 System Prompt）</span>
  description  TEXT NOT NULL,
  description_embedding vector(<span class="num">1536</span>),  <span class="cm">-- 用于语义检索</span>

  <span class="cm">-- 文件层</span>
  skill_path   TEXT NOT NULL,   <span class="cm">-- 指向存储中的 SKILL.md 路径</span>
  has_scripts  BOOLEAN DEFAULT false,
  has_refs     BOOLEAN DEFAULT false,
  has_assets   BOOLEAN DEFAULT false,

  <span class="cm">-- 权限与版本</span>
  owner_id     UUID REFERENCES users(id),
  visibility   VARCHAR(20) DEFAULT 'private',
  version      VARCHAR(20) DEFAULT '1.0.0',
  is_active    BOOLEAN DEFAULT true,

  <span class="cm">-- 统计（用于排序和推荐）</span>
  usage_count  INTEGER DEFAULT 0,
  avg_rating   FLOAT,
  created_at   TIMESTAMPTZ DEFAULT NOW()
);

<span class="cm">-- 用户安装的 Skill（多对多，支持个性化配置）</span>
<span class="kw">CREATE TABLE</span> skill_installations (
  user_id      UUID REFERENCES users(id),
  skill_id     UUID REFERENCES skills(id),
  is_enabled   BOOLEAN DEFAULT true,
  installed_at TIMESTAMPTZ DEFAULT NOW(),
  PRIMARY KEY (user_id, skill_id)
);</code><div class="code-lang">postgres schema</div></pre>
    </section>

    <div class="divider"></div>

    <!-- ═══ 8. 描述词优化 ═══ -->
    <section class="section" id="optimize">
      <div class="section-header">
        <span class="section-num">08</span>
        <div class="section-rule"></div>
      </div>
      <h2>Description 的系统性优化</h2>

      <p>Skill 上线之后，description 的触发准确率往往需要持续调优。这个过程可以系统化：构建一批「触发评估查询集」，用它来量化 description 的好坏，并指导优化方向。</p>

      <h3>构建触发评估集</h3>

      <p>为每个 Skill 准备 15~20 个测试查询，分为两类：</p>

      <pre><code>[
  <span class="cm">// 应该触发的查询（should_trigger: true）</span>
  <span class="cm">// 关键：要多样，覆盖正式/口语/隐含需求，包含具体细节</span>
  {
    <span class="prop">"query"</span>: <span class="str">"老板让我明天把上季度销售数据整理个报告，数据在 sales_q3.xlsx 里"</span>,
    <span class="prop">"should_trigger"</span>: <span class="val">true</span>
  },
  {
    <span class="prop">"query"</span>: <span class="str">"我有一份 CSV，里面是各城市的 GMV，能帮我做成可以发给投资人的东西吗"</span>,
    <span class="prop">"should_trigger"</span>: <span class="val">true</span>
  },

  <span class="cm">// 不应该触发的查询（should_trigger: false）</span>
  <span class="cm">// 关键：选「近似题」，而不是「风马牛」——测真实的边界</span>
  {
    <span class="prop">"query"</span>: <span class="str">"帮我分析一下这份 CSV 的数据分布，有没有异常值"</span>,
    <span class="prop">"should_trigger"</span>: <span class="val">false</span>  <span class="cm">// 这是探索分析，不是报告输出</span>
  },
  {
    <span class="prop">"query"</span>: <span class="str">"做个实时看板给运营团队，能自动刷新数据的那种"</span>,
    <span class="prop">"should_trigger"</span>: <span class="val">false</span>  <span class="cm">// 看板 Skill 更合适</span>
  }
]</code><div class="code-lang">trigger-eval-set.json</div></pre>

      <h3>自动优化循环</h3>

      <p>有了评估集，就可以构建自动优化循环：用模型本身来评估当前 description 在测试集上的表现，再用另一个模型来提出改进方案，迭代直到准确率收敛：</p>

      <pre><code><span class="kw">async function</span> <span class="fn">optimizeDescription</span>(skillPath, evalSet, maxIterations = <span class="num">5</span>) {
  <span class="kw">let</span> currentDesc = <span class="fn">parseSkillDescription</span>(skillPath);
  <span class="kw">let</span> bestDesc = currentDesc;
  <span class="kw">let</span> bestScore = <span class="num">0</span>;

  <span class="cm">// 将评估集拆分：60% 训练集，40% 留存测试集</span>
  <span class="kw">const</span> { train, test } = <span class="fn">splitEvalSet</span>(evalSet, <span class="num">0.6</span>);

  <span class="kw">for</span> (<span class="kw">let</span> i = <span class="num">0</span>; i &lt; maxIterations; i++) {
    <span class="cm">// 1. 用训练集评分（每个查询跑 3 次取均值，减少随机性）</span>
    <span class="kw">const</span> trainScore = <span class="kw">await</span> <span class="fn">evaluateDescription</span>(currentDesc, train, runs=<span class="num">3</span>);
    <span class="kw">const</span> testScore  = <span class="kw">await</span> <span class="fn">evaluateDescription</span>(currentDesc, test, runs=<span class="num">3</span>);

    <span class="cm">// 2. 用测试集分数决定是否保存（防止过拟合训练集）</span>
    <span class="kw">if</span> (testScore > bestScore) {
      bestScore = testScore;
      bestDesc = currentDesc;
    }

    <span class="cm">// 3. 分析失败案例，让模型提出改进</span>
    <span class="kw">const</span> failures = <span class="fn">getFailedCases</span>(currentDesc, train);
    currentDesc = <span class="kw">await</span> <span class="fn">proposeImprovedDescription</span>(currentDesc, failures);

    console.<span class="fn">log</span>(<span class="str">`Iter ${i+1}: train=${trainScore.toFixed(2)} test=${testScore.toFixed(2)}`</span>);
  }

  <span class="kw">return</span> { best_description: bestDesc, best_score: bestScore };
}</code><div class="code-lang">description-optimizer.ts</div></pre>

      <div class="callout">
        <div class="callout-title">最终建议</div>
        <p>Description 优化是一个持续过程，而不是一次性工作。随着用户使用 Skill 的方式积累，你会发现新的触发模式和遗漏场景。建议定期（如每月一次）用真实的对话日志补充评估集，持续迭代 description 质量。</p>
      </div>
    </section>

  </article>
</div>

<footer>
  <p style="margin-bottom:0.4rem;">动态指令路由：给大模型的技能操作手册体系</p>
  <p>Skill Routing · SKILL.md Protocol · Dynamic Context Injection · Agent Platform Design</p>
</footer>

</body>
</html>