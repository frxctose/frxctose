---
layout: default
title: Photos
permalink: /photos/
---

<style>
.photos-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(160px, 1fr));
  gap: 1rem;
  padding: 2rem 1rem;
  max-width: 1000px;
  margin: 0 auto;
}

.photo-card {
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
  text-decoration: none;
  color: inherit;
  background: rgba(255, 255, 255, 0.06);
  padding: 0.5rem;
  transition: transform 0.2s ease;
  min-width: 0; 
}

.photo-card:hover {
  transform: translateY(-3px);
}

.photo-thumb {
  aspect-ratio: 1 / 1;              /* square thumbs — tidy and uniform */
  background: rgba(0, 0, 0, 0.15);
  overflow: hidden;
  display: grid;
  place-items: center;
}

.photo-thumb img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.photo-card span {
  font-family: "flavors", sans-serif;
  font-size: 0.95rem;
  color: #ffff00;
  -webkit-text-stroke: 0.5px #ba00ff;
  text-align: center;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

@media (max-width: 1300px) {
  .photos-grid {
    grid-template-columns: repeat(auto-fill, minmax(120px, 1fr));
    gap: 0.6rem;
    padding: 1rem;
  }
  .photo-card span {
    font-size: 0.8rem;
  }
}
</style>

<div class="photos-grid">
  {% for photo in site.photos %}
    <a href="{{ photo.url | relative_url }}" class="photo-card">
      <div class="photo-thumb">
        {% if photo.images and photo.images.size > 0 %}
          <img src="{{ photo.images[0] | relative_url }}" alt="{{ photo.title }}">
        {% endif %}
      </div>
      <span>{{ photo.title }}</span>
    </a>
  {% endfor %}
</div>