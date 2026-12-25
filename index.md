---
layout: default
title: Home
---

<style>
/* ---------- Backdrop ---------- */
.backdrop {
  position: fixed;
  inset: 0px;
  z-index: -1;
  display: grid;
  place-items: center;
  pointer-events: none;
}

.backdrop img {
  max-width: 100%;
  max-height: 100%;
  width: auto;
  height: auto;
  display: block;


  -webkit-mask-image:
    linear-gradient(to right, transparent 0%, black 15%, black 85%, transparent 100%),
    linear-gradient(to bottom, transparent 0%, black 15%, black 85%, transparent 100%);
  -webkit-mask-composite: source-in;

  mask-image:
    linear-gradient(to right, transparent 0%, black 15%, black 85%, transparent 100%),
    linear-gradient(to bottom, transparent 0%, black 15%, black 85%, transparent 100%);
  mask-composite: intersect;
}


/* ≤900px: no mask on mobile — full image, no fade */
@media (max-width: 900px) {
  .backdrop img {
    -webkit-mask-image: none;
    mask-image: none;
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: center;
  }
}
</style>

<!-- Backdrop: image swap handled by <picture>, mask lives on the <img> -->
<div class="backdrop" aria-hidden="true">
  <picture>
    <source media="(max-width: 900px)"
            srcset="{{ '/assets/images/FRX Phone FINAL.jpg' | relative_url }}">
    <source media="(max-width: 1300px)"
            srcset="{{ '/assets/images/FRX Web Composition.jpg' | relative_url }}">
    <img src="{{ '/assets/images/BACKDROP WEB.jpg' | relative_url }}" alt="">
  </picture>
</div>

<!--Latest events bar-->
{% assign now = site.time | date: "%s" | plus: 0 %}
{% assign upcoming_events = site.events | where_exp: "e", "e.status == 'upcoming'" | sort: "date" %}

{% comment %} Build an array of only non-past events {% endcomment %}
{% assign active_events = "" | split: "" %}
{% for event in upcoming_events %}
  {% assign event_ts = event.date | date: "%s" | plus: 0 %}
  {% if event_ts >= now %}
    {% assign active_events = active_events | push: event %}
  {% endif %}
{% endfor %}

{% if active_events.size > 0 %}
<div class="event-bar">
  <span class="event-bar-label">UPCOMING:</span>
  <div class="event-bar-list">
    {% for event in active_events limit: 3 %}
      <a href="{{ event.url | relative_url }}"
         class="event-bar-item"
         data-event-date="{{ event.date | date: '%Y-%m-%d' }}">
        <span class="event-bar-title">{{ event.title }}</span>
        <span class="event-bar-date">{{ event.date | date: "%b %d" }}</span>
      </a>
    {% endfor %}
  </div>
</div>
{% endif %}

<script>
  (function() {
    var bar = document.querySelector('.event-bar');
    if (!bar) return;
    var items = bar.querySelectorAll('.event-bar-item');
    var now = new Date();
    items.forEach(function(item) {
      var iso = item.dataset.eventDate;
      if (!iso) return;
      if (new Date(iso) < now) item.remove();
    });
    if (!bar.querySelector('.event-bar-item')) bar.remove();
  })();
</script>

<div class="stage">
  <div class="home-menu collage">
    <a href="{{ '/events' | relative_url }}" class="home-tile" data-label="over"
       style="--l:44%; --t:25%; --w:25%; --r:0deg;
              --dl:46%; --dt:26%; --dw:26%; --dr:0deg;
              --z:3;">
      <img src="{{ '/assets/images/TV.png' | relative_url }}" alt="">
      <span>Events</span>
    </a>
    <a href="{{ '/about' | relative_url }}" class="home-tile" data-label="above"
       style="--l:-3%; --t:25%; --w:30%; --r:0deg;
              --dl:-8%; --dt:27%; --dw:31%; --dr:0deg;">
      <img src="{{ '/assets/images/SOUNDSYSTEM.png' | relative_url }}" alt="">
      <span>About</span>
    </a>
    <a href="{{ '/blog' | relative_url }}" class="home-tile"
       style="--l:70%; --t:48%; --w:14%; --r:2deg;
              --dl:72%; --dt:48%; --dw:14%; --dr:2deg;">
      <img src="{{ '/assets/images/FRXCTOSE NEWSPAPER.png' | relative_url }}" alt="">
      <span>Blog</span>
    </a>
    <a href="{{ '/' | relative_url }}" class="home-tile"
       style="--l:87%; --t:12%; --w:8%; --r:2deg;
              --dl:91%; --dt:9%; --dw:8%; --dr:2deg;">
      <img src="{{ '/assets/images/FRIENDSHIP.png' | relative_url }}" alt="">
      <span>Friendbook</span>
    </a>
    <a href="{{ '/photos' | relative_url }}" class="home-tile"
       style="--l:78%; --t:30%; --w:10%; --r:2deg;
              --dl:82%; --dt:29%; --dw:10%; --dr:2deg;">
      <img src="{{ '/assets/images/PHOTOS.png' | relative_url }}" alt="">
      <span>Photoalbum</span>
    </a>
    <!-- Non-link decorative images -->
    <div class="home-tile home-deco"
         style="--l:40%; --t:5%; --w:35%; --r:0deg;
                --dl:40%; --dt:5%; --dw:35%; --dr:0deg;
                --z:1;">
      <img src="{{ '/assets/images/POSTERS.png' | relative_url }}" alt="">
    </div>
    <div class="home-tile home-deco"
         style="--l:88%; --t:38%; --w:20%; --r:0deg;
                --dl:94%; --dt:37%; --dw:20%; --dr:0deg;
                --z:0;">
      <img src="{{ '/assets/images/LAPTOP.png' | relative_url }}" alt="">
    </div>
    <div class="home-tile home-deco"
         style="--l:26%; --t:27%; --w:23%; --r:0deg;
                --dl:22%; --dt:28%; --dw:25%; --dr:0deg;
                --z:1;">
      <img src="{{ '/assets/images/SILOUETTE 1.png' | relative_url }}" alt="">
    </div>
    <div class="home-tile home-deco"
         style="--l:36%; --t:70%; --w:37%; --r:0deg;
                --dl:36%; --dt:73%; --dw:39%; --dr:0deg;
                --z:0;">
      <img src="{{ '/assets/images/SILOUETTE 2.png' | relative_url }}" alt="">
    </div>
    <div class="home-tile home-deco"
         style="--l:75%; --t:75%; --w:16%; --r:0deg;
                --dl:80%; --dt:80%; --dw:16%; --dr:0deg;
                --z:0;">
      <img src="{{ '/assets/images/SHOPPING BAGS.png' | relative_url }}" alt="">
    </div>
    <div class="home-tile home-deco"
         style="--l:0%; --t:25%; --w:60%; --r:0deg;
                --dl:0%; --dt:30%; --dw:60%; --dr:0deg;
                --z:1;">
      <img src="{{ '/assets/images/MELODIES.png' | relative_url }}" alt="">
    </div>
  </div>

  <nav class="mobile-menu">
    <a href="{{ '/events' | relative_url }}">Events</a>
    <a href="{{ '/about' | relative_url }}">About</a>
    <a href="{{ '/blog' | relative_url }}">Blog</a>
    <a href="{{ '/photos' | relative_url }}">Photoalbum</a>
    <a href="{{ '/' | relative_url }}">Friendbook</a>
    <a href="{{ '/' | relative_url }}">Chat</a>
  </nav>
</div>