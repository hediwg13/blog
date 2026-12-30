---
layout: default
---

<style>
  .cat-tabs {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin: 16px 0 24px 0;
  }
  .cat-btn {
    padding: 6px 14px;
    border: 1px solid #d0d7de;
    border-radius: 20px;
    background: #fff;
    color: #24292f;
    font-size: 14px;
    cursor: pointer;
    transition: all 0.15s ease;
  }
  .cat-btn:hover {
    background: #f6f8fa;
  }
  .cat-btn.active {
    background: #24292f;
    color: #fff;
    border-color: #24292f;
  }
  .post-item {
    list-style: none;
    margin-bottom: 18px;
    padding-bottom: 14px;
    border-bottom: 1px solid #eaecef;
  }
  .post-list-custom {
    margin-left: 0;
    padding-left: 0;
  }
  .cat-badge {
    display: inline-block;
    font-size: 12px;
    padding: 2px 8px;
    border-radius: 12px;
    margin-left: 8px;
    vertical-align: middle;
    font-weight: 500;
  }
  .cat-독후감 { background: #ddf4ff; color: #0969da; }
  .cat-정보성-글 { background: #dafbe1; color: #1a7f37; }
  .cat-주절주절 { background: #fff8c5; color: #9a6700; }
  .post-meta-line {
    font-size: 13px;
    color: #6e7781;
    margin-bottom: 4px;
  }
</style>

<div class="home">
  <h1 class="page-heading">글 목록</h1>

  <div class="cat-tabs" role="tablist">
    <button class="cat-btn active" data-cat="all">전체 ({{ site.posts | size }})</button>
    <button class="cat-btn" data-cat="독후감">1) 독후감 ({{ site.posts | where: "category", "독후감" | size }})</button>
    <button class="cat-btn" data-cat="정보성 글">2) 정보성 글 ({{ site.posts | where: "category", "정보성 글" | size }})</button>
    <button class="cat-btn" data-cat="주절주절">3) 주절주절 ({{ site.posts | where: "category", "주절주절" | size }})</button>
  </div>

  <ul class="post-list-custom">
    {% for post in site.posts %}
      <li class="post-item" data-category="{{ post.category }}">
        <div class="post-meta-line">
          <span>{{ post.date | date: "%Y-%m-%d" }}</span>
          {% if post.category %}
            <span class="cat-badge cat-{{ post.category | replace: ' ', '-' }}">{{ post.category }}</span>
          {% endif %}
        </div>
        <h3 style="margin: 0;">
          <a class="post-link" href="{{ post.url | relative_url }}">{{ post.title | escape }}</a>
        </h3>
      </li>
    {% endfor %}
  </ul>
</div>

<script>
  (function () {
    const buttons = document.querySelectorAll('.cat-btn');
    const items = document.querySelectorAll('.post-item');
    buttons.forEach(function (btn) {
      btn.addEventListener('click', function () {
        buttons.forEach(function (b) { b.classList.remove('active'); });
        btn.classList.add('active');
        const target = btn.getAttribute('data-cat');
        items.forEach(function (item) {
          if (target === 'all' || item.getAttribute('data-category') === target) {
            item.style.display = '';
          } else {
            item.style.display = 'none';
          }
        });
      });
    });
  })();
</script>
