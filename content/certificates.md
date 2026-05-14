---
title: "Certificates"
description: "My professional certificates and credentials"
---

<style>
.cert-gallery {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 1.5rem;
  margin: 1.5rem 0;
}
.cert-card {
  border: 1px solid var(--border);
  border-radius: 8px;
  overflow: hidden;
  transition: transform 0.2s, box-shadow 0.2s;
  background: var(--entry);
}
.cert-card:hover {
  transform: translateY(-3px);
  box-shadow: 0 4px 12px rgba(0,0,0,0.15);
}
.cert-card a {
  text-decoration: none;
  color: inherit;
}
.cert-thumb {
  width: 100%;
  height: 200px;
  overflow: hidden;
  background: var(--code-bg);
  display: flex;
  align-items: center;
  justify-content: center;
}
.cert-thumb img,
.cert-thumb embed,
.cert-thumb canvas {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
.pdf-thumb canvas {
  display: block;
  object-fit: contain;
}
.pdf-label {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 100%;
  font-size: 0.85rem;
  opacity: 0.6;
}
.cert-info {
  padding: 1rem;
}
.cert-title {
  font-weight: 600;
  font-size: 0.95rem;
  line-height: 1.3;
  margin-bottom: 0.3rem;
}
.cert-date {
  font-size: 0.85rem;
  opacity: 0.7;
}
.category-title {
  margin-top: 2rem;
  margin-bottom: 1rem;
}
.cert-view-controls {
  display: flex;
  gap: 0.5rem;
  margin-bottom: 1.5rem;
}
.cert-view-btn {
  padding: 0.35rem 0.8rem;
  border: 1px solid var(--border);
  border-radius: 6px;
  cursor: pointer;
  font-size: 0.85rem;
  background: var(--entry);
  color: var(--primary);
  transition: all 0.2s;
}
.cert-view-btn:hover {
  border-color: var(--primary);
}
.cert-view-btn.active {
  background: var(--primary);
  color: var(--theme);
  border-color: var(--primary);
}
.cert-gallery.list-view {
  grid-template-columns: 1fr;
}
.cert-gallery.list-view .cert-card {
  display: flex;
  flex-direction: row;
}
.cert-gallery.list-view .cert-thumb {
  width: 150px;
  height: 100px;
  flex-shrink: 0;
}
.cert-gallery.list-view .cert-info {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: center;
}
.cert-gallery.compact-view {
  grid-template-columns: 1fr;
  gap: 0.35rem;
}
.cert-gallery.compact-view .cert-card {
  display: flex;
  align-items: center;
  padding: 0.5rem 1rem;
  border-radius: 6px;
}
.cert-gallery.compact-view .cert-thumb {
  display: none;
}
.cert-gallery.compact-view .cert-info {
  padding: 0;
  display: flex;
  align-items: center;
  justify-content: space-between;
  width: 100%;
}
.cert-gallery.compact-view .cert-title {
  margin-bottom: 0;
}
</style>

<div class="cert-view-controls">
  <button class="cert-view-btn active" data-view="grid">Grid</button>
  <button class="cert-view-btn" data-view="list">List</button>
  <button class="cert-view-btn" data-view="compact">Compact</button>
</div>

## Programming & Development

<div class="cert-gallery">
  <div class="cert-card">
    <a href="/blog/certificates/2025-04-01-coursera-data-structures-python-course.pdf" target="_blank">
      <div class="cert-thumb pdf-thumb" data-pdf="/blog/certificates/2025-04-01-coursera-data-structures-python-course.pdf">
        <span class="pdf-label">Loading preview...</span>
      </div>
    </a>
    <div class="cert-info">
      <div class="cert-title"><a href="/blog/certificates/2025-04-01-coursera-data-structures-python-course.pdf" target="_blank">Data Structures with Python</a></div>
      <div class="cert-date">Apr 2025</div>
    </div>
  </div>
  <div class="cert-card">
    <a href="/blog/certificates/2025-04-01-coursera-programming-for-everybody-python-course.pdf" target="_blank">
      <div class="cert-thumb pdf-thumb" data-pdf="/blog/certificates/2025-04-01-coursera-programming-for-everybody-python-course.pdf">
        <span class="pdf-label">Loading preview...</span>
      </div>
    </a>
    <div class="cert-info">
      <div class="cert-title"><a href="/blog/certificates/2025-04-01-coursera-programming-for-everybody-python-course.pdf" target="_blank">Programming for Everybody (Python)</a></div>
      <div class="cert-date">Apr 2025</div>
    </div>
  </div>
  <div class="cert-card">
    <a href="/blog/certificates/2025-06-13-coursera-getting-started-with-go-course.pdf" target="_blank">
      <div class="cert-thumb pdf-thumb" data-pdf="/blog/certificates/2025-06-13-coursera-getting-started-with-go-course.pdf">
        <span class="pdf-label">Loading preview...</span>
      </div>
    </a>
    <div class="cert-info">
      <div class="cert-title"><a href="/blog/certificates/2025-06-13-coursera-getting-started-with-go-course.pdf" target="_blank">Getting Started with Go</a></div>
      <div class="cert-date">Jun 2025</div>
    </div>
  </div>
  <div class="cert-card">
    <a href="/blog/certificates/2025-06-16-coursera-function-methods-interfaces-in-go-course.pdf" target="_blank">
      <div class="cert-thumb pdf-thumb" data-pdf="/blog/certificates/2025-06-16-coursera-function-methods-interfaces-in-go-course.pdf">
        <span class="pdf-label">Loading preview...</span>
      </div>
    </a>
    <div class="cert-info">
      <div class="cert-title"><a href="/blog/certificates/2025-06-16-coursera-function-methods-interfaces-in-go-course.pdf" target="_blank">Functions, Methods & Interfaces in Go</a></div>
      <div class="cert-date">Jun 2025</div>
    </div>
  </div>
  <div class="cert-card">
    <a href="/blog/certificates/2025-06-28-coursera-concurrency-in-go-course.pdf" target="_blank">
      <div class="cert-thumb pdf-thumb" data-pdf="/blog/certificates/2025-06-28-coursera-concurrency-in-go-course.pdf">
        <span class="pdf-label">Loading preview...</span>
      </div>
    </a>
    <div class="cert-info">
      <div class="cert-title"><a href="/blog/certificates/2025-06-28-coursera-concurrency-in-go-course.pdf" target="_blank">Concurrency in Go</a></div>
      <div class="cert-date">Jun 2025</div>
    </div>
  </div>
  <div class="cert-card">
    <a href="/blog/certificates/2025-06-28-coursera-programming-with-go-course.pdf" target="_blank">
      <div class="cert-thumb pdf-thumb" data-pdf="/blog/certificates/2025-06-28-coursera-programming-with-go-course.pdf">
        <span class="pdf-label">Loading preview...</span>
      </div>
    </a>
    <div class="cert-info">
      <div class="cert-title"><a href="/blog/certificates/2025-06-28-coursera-programming-with-go-course.pdf" target="_blank">Programming with Go</a></div>
      <div class="cert-date">Jun 2025</div>
    </div>
  </div>
</div>

## Machine Learning & AI

<div class="cert-gallery">
  <div class="cert-card">
    <a href="/blog/certificates/2025-04-27-coursera-introduction-to-machine-learning-course.pdf" target="_blank">
      <div class="cert-thumb pdf-thumb" data-pdf="/blog/certificates/2025-04-27-coursera-introduction-to-machine-learning-course.pdf">
        <span class="pdf-label">Loading preview...</span>
      </div>
    </a>
    <div class="cert-info">
      <div class="cert-title"><a href="/blog/certificates/2025-04-27-coursera-introduction-to-machine-learning-course.pdf" target="_blank">Introduction to Machine Learning</a></div>
      <div class="cert-date">Apr 2025</div>
    </div>
  </div>
  <div class="cert-card">
    <a href="/blog/certificates/2025-04-27-coursera-managing-machine-learning-projects-course.pdf" target="_blank">
      <div class="cert-thumb pdf-thumb" data-pdf="/blog/certificates/2025-04-27-coursera-managing-machine-learning-projects-course.pdf">
        <span class="pdf-label">Loading preview...</span>
      </div>
    </a>
    <div class="cert-info">
      <div class="cert-title"><a href="/blog/certificates/2025-04-27-coursera-managing-machine-learning-projects-course.pdf" target="_blank">Managing Machine Learning Projects</a></div>
      <div class="cert-date">Apr 2025</div>
    </div>
  </div>
</div>

## Hackathons & Events

<div class="cert-gallery">
  <div class="cert-card">
    <a href="/blog/certificates/2025-iiit-bbsr-hackathon.jpg" target="_blank">
      <div class="cert-thumb">
        <img src="/blog/certificates/2025-iiit-bbsr-hackathon.jpg" alt="IIIT Bhubaneswar Hackathon" loading="lazy">
      </div>
      <div class="cert-info">
        <div class="cert-title">IIIT Bhubaneswar Hackathon</div>
        <div class="cert-date">2025</div>
      </div>
    </a>
  </div>
</div>

## Open Source Contributions

<div class="cert-gallery">
  <div class="cert-card">
    <a href="/blog/certificates/2026-swoc-participation-osc.png" target="_blank">
      <div class="cert-thumb">
        <img src="/blog/certificates/2026-swoc-participation-osc.png" alt="SWoC Participation" loading="lazy">
      </div>
      <div class="cert-info">
        <div class="cert-title">SWoC Participation</div>
        <div class="cert-date">2026</div>
      </div>
    </a>
  </div>
  <div class="cert-card">
    <a href="/blog/certificates/2026-swoc-top-contributor-osc.png" target="_blank">
      <div class="cert-thumb">
        <img src="/blog/certificates/2026-swoc-top-contributor-osc.png" alt="SWoC Top Contributor" loading="lazy">
      </div>
      <div class="cert-info">
        <div class="cert-title">SWoC Top Contributor</div>
        <div class="cert-date">2026</div>
      </div>
    </a>
  </div>
</div>

<script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>
<script>
pdfjsLib.GlobalWorkerOptions.workerSrc = 'https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js';

document.addEventListener('DOMContentLoaded', function() {
  document.querySelectorAll('.pdf-thumb').forEach(function(container) {
    var url = container.dataset.pdf;
    if (!url) return;

    pdfjsLib.getDocument(url).promise.then(function(pdf) {
      return pdf.getPage(1);
    }).then(function(page) {
      var viewport = page.getViewport({ scale: 0.4 });
      var canvas = document.createElement('canvas');
      canvas.width = viewport.width;
      canvas.height = viewport.height;
      return page.render({ canvasContext: canvas.getContext('2d'), viewport: viewport }).promise.then(function() {
        container.innerHTML = '';
        container.appendChild(canvas);
      });
    }).catch(function() {
      container.innerHTML = '<span class="pdf-label">Preview unavailable</span>';
    });
  });

  function setView(view) {
    document.querySelectorAll('.cert-gallery').forEach(function(g) {
      g.classList.remove('grid-view', 'list-view', 'compact-view');
      g.classList.add(view + '-view');
    });
    document.querySelectorAll('.cert-view-btn').forEach(function(b) {
      b.classList.toggle('active', b.dataset.view === view);
    });
    localStorage.setItem('certView', view);
  }

  document.querySelectorAll('.cert-view-btn').forEach(function(b) {
    b.addEventListener('click', function() {
      setView(this.dataset.view);
    });
  });

  var saved = localStorage.getItem('certView');
  if (saved) setView(saved);
});
</script>
