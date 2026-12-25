---
layout: default
title: Blog
permalink: /blog/
---

<style>
/* Filter bar */
.posts-filter {
  display: flex;
  gap: 0.75rem;
  justify-content: center;
  padding: 1.5rem 1rem 0;
  flex-wrap: wrap;
}

.posts-filter button {
  font-family: "flavors", sans-serif;
  font-size: 1.25rem;
  padding: 0.4rem 1.2rem;
  border: 2px solid #ba00ff;
  border-radius: 999px;
  background: transparent;
  color: #ffff00;
  cursor: pointer;
  -webkit-text-stroke: 0.5px #ba00ff;
  transition: background 0.2s ease, color 0.2s ease;
}

.posts-filter button:hover {
  background: rgba(186, 0, 255, 0.3);
}

.posts-filter button.is-active {
  background: #ba00ff;
  color: #ffff00;
}

/* Grid */
.posts-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 1.5rem;
  padding: 2rem 0;
  max-width: 1100px;
  margin: 0 auto;
}

.post-card {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  text-decoration: none;
  color: inherit;
  background: rgba(255, 255, 255, 0.06);
  padding: 0.75rem;
  transition: transform 0.2s ease;
  min-width: 0; 
}

.post-card:hover {
  transform: translateY(-3px);
}

.post-card[hidden] {
  display: none;
}

.post-thumb {
  aspect-ratio: 3 / 4;
  background: rgba(0, 0, 0, 0.15);
  overflow: hidden;
  display: grid;
  place-items: center;
}

.post-thumb img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

/* Big title used when there is no image */
.post-title-big {
  flex: 1;
  display: grid;
  place-items: center;
  padding: 1.5rem 0.75rem;
  font-family: "flavors", sans-serif;
  font-size: 1.5rem;
  color: #ffff00;
  -webkit-text-stroke: 1px #ba00ff;
  text-align: center;
  line-height: 1.2;
  background: rgba(0, 0, 0, 0.15);
  min-height: 12rem;
  word-break: break-word;
}

.status-badge {
  display: inline-block;
  align-self: flex-start;
  padding: 0.2rem 0.6rem;
  font-family: "flavors", sans-serif;
  font-size: 0.85rem;
  border-radius: 999px;
  color: #ffff00;
  background: rgba(0, 0, 0, 0.25);
  -webkit-text-stroke: 0.5px #ba00ff;
  max-width: 100%;
  white-space: normal;
  word-break: break-word;
}

.status-current {
  background: #ba00ff;
}

.status-past {
  background: rgba(0, 0, 0, 0.35);
  opacity: 0.8;
}

@media (max-width: 1300px) {
  .posts-grid {
    grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
    gap: 1rem;
    padding: 1rem;
  }
}
</style>

<div class="posts-filter" id="posts-filter">
  <button type="button" data-filter="all" class="is-active">All</button>
  <button type="button" data-filter="current">Current</button>
  <button type="button" data-filter="past">Past</button>
</div>

<div class="posts-grid" id="post-grid">
  {% for post in site.blog %}
  <a href="{{ post.url | relative_url }}" class="post-card" data-status="{{ post.status }}">
    {% if post.images and post.images.size > 0 %}
      <div class="post-thumb">
        <img src="{{ post.images[0] | relative_url }}" alt="{{ post.title }}">
      </div>
      <span class="status-badge">{{ post.title }}</span>
      <span class="status-badge status-{{ post.status }}">
        {{ post.status | capitalize }}
      </span>
    {% else %}
      <div class="post-title-big">{{ post.title }}</div>
      <span class="status-badge status-{{ post.status }}">
        {{ post.status | capitalize }}
      </span>
    {% endif %}

  </a>
{% endfor %}
</div>

<script>
(function () {
  var filterBar = document.getElementById('posts-filter');
  var grid = document.getElementById('post-grid');
  if (!filterBar || !grid) return;

  var cards = Array.prototype.slice.call(grid.querySelectorAll('.post-card'));
  var buttons = Array.prototype.slice.call(filterBar.querySelectorAll('button'));

  function applyFilter(value) {
    cards.forEach(function (card) {
      var status = (card.dataset.status || '').toLowerCase();
      var show = value === 'all' || status === value;
      if (show) {
        card.removeAttribute('hidden');
      } else {
        card.setAttribute('hidden', '');
      }
    });
  }

  buttons.forEach(function (btn) {
    btn.addEventListener('click', function () {
      buttons.forEach(function (b) { b.classList.remove('is-active'); });
      btn.classList.add('is-active');
      applyFilter(btn.dataset.filter);
    });
  });

  applyFilter('all');
})();
</script>