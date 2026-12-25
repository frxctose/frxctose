---
layout: default
title: Events
permalink: /events/
---

<style>
/* Filter bar */
.events-filter {
  display: flex;
  gap: 0.75rem;
  justify-content: center;
  padding: 1.5rem 1rem 0;
  flex-wrap: wrap;
}

.events-filter button {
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

.events-filter button:hover {
  background: rgba(186, 0, 255, 0.3);
}

.events-filter button.is-active {
  background: #ba00ff;
  color: #ffff00;
}

/* Grid */
.events-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 1.5rem;
  padding: 2rem 0;
  max-width: 1100px;
  margin: 0 auto;
}

.event-card {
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

.event-card:hover {
  transform: translateY(-3px);
}

.event-card[hidden] {
  display: none;
}

.event-thumb {
  aspect-ratio: 3 / 4;
  background: rgba(0, 0, 0, 0.15);
  overflow: hidden;
  display: grid;
  place-items: center;
}

.event-thumb img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

/* Big title used when there is no image */
.event-title-big {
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

.status-upcoming {
  background: #ba00ff;
}

.status-past {
  background: rgba(0, 0, 0, 0.35);
  opacity: 0.8;
}

@media (max-width: 900px) {
  .events-grid {
    grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
    gap: 1rem;
    padding: 1rem;
  }
  .event-title-big {
    font-size: 1.2rem;
    min-height: 9rem;
  }
}
</style>

<div class="events-filter" id="events-filter">
  <button type="button" data-filter="all" class="is-active">All</button>
  <button type="button" data-filter="upcoming">Upcoming</button>
  <button type="button" data-filter="past">Past</button>
</div>

<div class="events-grid" id="event-grid">
  {% for event in site.events %}
  <a href="{{ event.url | relative_url }}" class="event-card" data-status="{{ event.status }}">

    {% if event.images and event.images.size > 0 %}
      <div class="event-thumb">
        <img src="{{ event.images[0] | relative_url }}" alt="{{ event.title }}">
      </div>
      <span class="status-badge">{{ event.title }}</span>
      <span class="status-badge status-{{ event.status }}">
        {{ event.status | capitalize }}
      </span>
    {% else %}
      <div class="event-title-big">{{ event.title }}</div>
      <span class="status-badge status-{{ event.status }}">
        {{ event.status | capitalize }}
      </span>
    {% endif %}

  </a>
{% endfor %}
</div>

<script>
(function () {
  var filterBar = document.getElementById('events-filter');
  var grid = document.getElementById('event-grid');
  if (!filterBar || !grid) return;

  var cards = Array.prototype.slice.call(grid.querySelectorAll('.event-card'));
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