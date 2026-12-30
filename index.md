---
layout: default
---

<style>
  .index-wrap {
    max-width: 880px;
    margin: 0 auto;
  }

  .index-hero {
    padding: 36px 36px 32px;
    margin-bottom: 24px;
  }

  .index-hero-title {
    margin: 16px 0 10px;
    font-size: clamp(28px, 4vw, 42px);
    font-weight: 500;
    letter-spacing: -0.025em;
    line-height: 1.18;
    color: var(--blue);
  }

  .index-hero-sub {
    margin: 0 0 24px;
    font-size: 16px;
    color: var(--blue-body);
    line-height: 1.6;
  }

  .hero-banner-wrap {
    margin-bottom: 36px;
    border: 1px solid var(--blue-border);
    background: var(--cream);
    overflow: hidden;
  }

  .hero-banner-img {
    display: block;
    width: 100%;
    height: auto;
    max-height: 360px;
    object-fit: cover;
  }

  .filter-bar {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
  }

  .filter-pill {
    padding: 7px 15px;
    border-radius: 9999px;
    border: 1px solid var(--blue-border);
    background: var(--cream);
    color: var(--blue);
    font-family: inherit;
    font-size: 13.5px;
    font-weight: 500;
    cursor: pointer;
    transition: all 0.15s ease;
  }

  .filter-pill:hover {
    border-color: var(--blue);
    background: rgba(23, 57, 182, 0.06);
  }

  .filter-pill.active {
    background: var(--blue);
    color: var(--cream);
    border-color: var(--blue);
  }

  .editorial-list {
    border-top: 1px solid var(--blue-line);
  }

  .editorial-row {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 20px;
    padding: 18px 8px;
    border-bottom: 1px solid var(--blue-line);
    transition: background 0.15s ease;
  }

  .editorial-row:hover {
    background: rgba(23, 57, 182, 0.035);
  }

  .row-main {
    display: flex;
    align-items: center;
    gap: 18px;
    min-width: 0;
    flex: 1;
  }

  .row-thumb {
    width: 112px;
    height: 78px;
    flex-shrink: 0;
    border: 1px solid var(--blue-line);
    background: var(--cream);
    overflow: hidden;
  }

  .row-thumb img {
    display: block;
    width: 100%;
    height: 100%;
    object-fit: cover;
  }

  .row-left {
    display: flex;
    flex-direction: column;
    gap: 7px;
    min-width: 0;
  }

  .row-meta {
    display: flex;
    align-items: center;
    gap: 10px;
    font-size: 12.5px;
    color: var(--blue-muted);
    font-weight: 500;
  }

  .row-title {
    margin: 0;
    font-size: 17.5px;
    font-weight: 500;
    line-height: 1.4;
    letter-spacing: -0.015em;
    color: var(--blue);
  }

  .row-arrow {
    font-size: 18px;
    color: var(--blue-muted);
    flex-shrink: 0;
    transition: transform 0.15s ease, color 0.15s ease;
  }

  .editorial-row:hover .row-arrow {
    transform: translateX(4px);
    color: var(--blue);
  }

  @media (max-width: 640px) {
    .index-hero { padding: 24px 20px; }
    .row-thumb { width: 84px; height: 60px; }
    .row-main { gap: 14px; }
    .row-title { font-size: 15.5px; }
  }
</style>

<div class="index-wrap">
  <section class="index-hero graph-box">
    <span class="pill-badge">Editorial Archive</span>
    <h1 class="index-hero-title">독후감 · 논문 · 생각 아카이브</h1>
    <p class="index-hero-sub">X(@twi1526304)에 기록한 책, 논문, 리포트 요약과 짧은 단상들을 모아둔 공간입니다.</p>

    <div class="filter-bar" role="tablist">
      <button class="filter-pill active" data-cat="all">전체 ({{ site.posts | size }})</button>
      <button class="filter-pill" data-cat="독후감">독후감 ({{ site.posts | where: "category", "독후감" | size }})</button>
      <button class="filter-pill" data-cat="정보성 글">정보성 글 ({{ site.posts | where: "category", "정보성 글" | size }})</button>
      <button class="filter-pill" data-cat="주절주절">주절주절 ({{ site.posts | where: "category", "주절주절" | size }})</button>
    </div>
  </section>

  <div class="hero-banner-wrap">
    <img class="hero-banner-img" src="{{ '/assets/images/hero-archive-banner.jpg' | relative_url }}" alt="독후감 · 논문 · 생각 아카이브 표지">
  </div>

  <section class="editorial-list" id="editorialList">
    {% for post in site.posts %}
      <a class="editorial-row" href="{{ post.url | relative_url }}" data-category="{{ post.category }}">
        <div class="row-main">
          {% if post.cover %}
          <div class="row-thumb">
            <img src="{{ post.cover | relative_url }}" alt="{{ post.title | escape }}" loading="lazy">
          </div>
          {% endif %}
          <div class="row-left">
            <div class="row-meta">
              <span class="pill-badge" style="padding: 2px 10px; font-size: 11.5px;">{{ post.category }}</span>
              <span>{{ post.date | date: "%Y.%m.%d" }}</span>
            </div>
            <h2 class="row-title">{{ post.title | escape }}</h2>
          </div>
        </div>
        <span class="row-arrow">→</span>
      </a>
    {% endfor %}
  </section>
</div>

<script>
  (function () {
    const pills = document.querySelectorAll('.filter-pill');
    const rows = document.querySelectorAll('.editorial-row');

    function applyFilter(cat) {
      pills.forEach(function (p) {
        p.classList.toggle('active', p.getAttribute('data-cat') === cat);
      });
      rows.forEach(function (row) {
        if (cat === 'all' || row.getAttribute('data-category') === cat) {
          row.style.display = 'flex';
        } else {
          row.style.display = 'none';
        }
      });
    }

    const params = new URLSearchParams(window.location.search);
    const initialCat = params.get('cat');
    if (initialCat) {
      applyFilter(initialCat);
    }

    pills.forEach(function (pill) {
      pill.addEventListener('click', function () {
        applyFilter(pill.getAttribute('data-cat'));
      });
    });
  })();
</script>
