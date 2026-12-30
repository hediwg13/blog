---
layout: default
---

<style>
  /* Bento Category Grid (inspired by gaspardcourrier.com) */
  .bento-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: var(--grid-gap);
    background: var(--ink);
  }

  .bento-tile {
    padding: 20px;
    min-height: 155px;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    cursor: pointer;
    position: relative;
    border: none;
    text-align: left;
    font-family: inherit;
    color: var(--ink);
    transition: transform 0.15s ease;
  }

  .bento-tile.tile-all    { background: var(--paper); }
  .bento-tile.tile-book   { background: var(--magenta); }
  .bento-tile.tile-info   { background: var(--blue); }
  .bento-tile.tile-random { background: var(--green); }

  .tile-top {
    display: flex;
    justify-content: space-between;
    align-items: flex-start;
    width: 100%;
  }

  .tile-num {
    font-size: 13px;
    font-weight: 800;
    padding: 3px 8px;
    background: var(--ink);
    color: var(--paper);
    transition: background 0.18s, color 0.18s;
  }

  .bento-tile.tile-all:hover .tile-num,
  .bento-tile.tile-all.active .tile-num { background: var(--orange); color: var(--ink); }

  .bento-tile.tile-book:hover .tile-num,
  .bento-tile.tile-book.active .tile-num { background: var(--orange); color: var(--ink); }

  .bento-tile.tile-info:hover .tile-num,
  .bento-tile.tile-info.active .tile-num { background: var(--magenta); color: var(--ink); }

  .bento-tile.tile-random:hover .tile-num,
  .bento-tile.tile-random.active .tile-num { background: var(--magenta); color: var(--ink); }

  .tile-arrow {
    font-size: 20px;
    font-weight: 800;
    line-height: 1;
  }

  .tile-bottom {
    margin-top: 22px;
  }

  .tile-label {
    font-size: clamp(20px, 2.2vw, 28px);
    font-weight: 800;
    letter-spacing: -0.03em;
    line-height: 1.05;
    margin: 0 0 6px 0;
  }

  .tile-count {
    font-size: 12px;
    font-weight: 700;
    text-transform: uppercase;
    letter-spacing: 0.05em;
    opacity: 0.85;
  }

  .bento-tile.active {
    outline: 4px solid var(--ink);
    outline-offset: -4px;
  }

  /* Post Grid */
  .posts-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: var(--grid-gap);
    background: var(--ink);
  }

  .post-card {
    background: var(--paper);
    display: grid;
    grid-template-columns: 14px 1fr;
    min-height: 132px;
    transition: background 0.15s ease;
  }

  .post-card:hover {
    background: var(--panel);
  }

  .card-stripe {
    background: var(--grey);
  }
  .card-stripe.cat-독후감 { background: var(--magenta); }
  .card-stripe.cat-정보성-글 { background: var(--blue); }
  .card-stripe.cat-주절주절 { background: var(--green); }

  .card-body {
    padding: 18px 20px;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    gap: 12px;
  }

  .card-meta {
    display: flex;
    justify-content: space-between;
    align-items: center;
    font-size: 12px;
    font-weight: 700;
    letter-spacing: 0.03em;
  }

  .card-cat-tag {
    padding: 2px 8px;
    border: 2px solid var(--ink);
    font-size: 11px;
    font-weight: 800;
  }
  .card-cat-tag.cat-독후감 { background: var(--magenta); }
  .card-cat-tag.cat-정보성-글 { background: var(--blue); }
  .card-cat-tag.cat-주절주절 { background: var(--green); }

  .card-title-row {
    display: flex;
    justify-content: space-between;
    align-items: flex-end;
    gap: 12px;
  }

  .card-title {
    margin: 0;
    font-size: 18px;
    font-weight: 800;
    line-height: 1.35;
    letter-spacing: -0.02em;
  }

  .card-go {
    font-size: 18px;
    font-weight: 800;
    flex-shrink: 0;
    transition: transform 0.15s ease;
  }

  .post-card:hover .card-go {
    transform: translate(3px, -3px);
  }

  @media (max-width: 900px) {
    .bento-grid { grid-template-columns: repeat(2, 1fr); }
    .posts-grid { grid-template-columns: 1fr; }
  }

  @media (max-width: 500px) {
    .bento-tile { min-height: 120px; padding: 14px; }
  }
</style>

<section class="bento-grid" role="tablist" aria-label="카테고리 필터">
  <button class="bento-tile tile-all active" data-cat="all">
    <div class="tile-top">
      <span class="tile-num">00</span>
      <span class="tile-arrow">↘</span>
    </div>
    <div class="tile-bottom">
      <h2 class="tile-label">ALL POSTS</h2>
      <div class="tile-count">전체 아카이브 · {{ site.posts | size }}편</div>
    </div>
  </button>

  <button class="bento-tile tile-book" data-cat="독후감">
    <div class="tile-top">
      <span class="tile-num">01</span>
      <span class="tile-arrow">↗</span>
    </div>
    <div class="tile-bottom">
      <h2 class="tile-label">독후감</h2>
      <div class="tile-count">BOOK REVIEWS · {{ site.posts | where: "category", "독후감" | size }}편</div>
    </div>
  </button>

  <button class="bento-tile tile-info" data-cat="정보성 글">
    <div class="tile-top">
      <span class="tile-num">02</span>
      <span class="tile-arrow">↗</span>
    </div>
    <div class="tile-bottom">
      <h2 class="tile-label">정보성 글</h2>
      <div class="tile-count">PAPERS &amp; REPORTS · {{ site.posts | where: "category", "정보성 글" | size }}편</div>
    </div>
  </button>

  <button class="bento-tile tile-random" data-cat="주절주절">
    <div class="tile-top">
      <span class="tile-num">03</span>
      <span class="tile-arrow">↗</span>
    </div>
    <div class="tile-bottom">
      <h2 class="tile-label">주절주절</h2>
      <div class="tile-count">THOUGHTS &amp; ESSAYS · {{ site.posts | where: "category", "주절주절" | size }}편</div>
    </div>
  </button>
</section>

<section class="posts-grid" id="postsGrid">
  {% for post in site.posts %}
    <a class="post-card" href="{{ post.url | relative_url }}" data-category="{{ post.category }}">
      <div class="card-stripe cat-{{ post.category | replace: ' ', '-' }}"></div>
      <div class="card-body">
        <div class="card-meta">
          <span>{{ post.date | date: "%Y.%m.%d" }}</span>
          <span class="card-cat-tag cat-{{ post.category | replace: ' ', '-' }}">{{ post.category }}</span>
        </div>
        <div class="card-title-row">
          <h3 class="card-title">{{ post.title | escape }}</h3>
          <span class="card-go">↗</span>
        </div>
      </div>
    </a>
  {% endfor %}
</section>

<script>
  (function () {
    const tiles = document.querySelectorAll('.bento-tile');
    const cards = document.querySelectorAll('.post-card');
    tiles.forEach(function (tile) {
      tile.addEventListener('click', function () {
        tiles.forEach(function (t) { t.classList.remove('active'); });
        tile.classList.add('active');
        const target = tile.getAttribute('data-cat');
        cards.forEach(function (card) {
          if (target === 'all' || card.getAttribute('data-category') === target) {
            card.style.display = 'grid';
          } else {
            card.style.display = 'none';
          }
        });
      });
    });
  })();
</script>
