---
title: Cover Quiz
layout: page
permalink: /cover-quiz.html
---

## Did the New Hero Make the Cover?

This archive asks one question of every debut from 1938 to 1960: **does the character who debuts inside appear on the cover?** Now it's your turn. Look at each cover, decide, and see how you compare with DC's editors.

{% assign quiz = site.data[site.metadata] | where_exp: "item", "item.subject contains 'Debut'" %}

<div id="quiz" class="card my-4">
  <div class="card-body">
    <div id="quiz-progress" class="mb-2 small text-uppercase fw-semibold"></div>
    <div class="row g-4 align-items-start">
      <div class="col-md-5 text-center">
        <img id="quiz-cover" class="img-fluid rounded shadow-sm" src="" alt="">
      </div>
      <div class="col-md-7">
        <h3 id="quiz-title" class="mb-1"></h3>
        <p id="quiz-year" class="mb-3"></p>
        <p id="quiz-question" class="fs-5"></p>
        <div id="quiz-buttons" class="d-flex flex-wrap gap-2 mb-3">
          <button type="button" class="btn btn-primary" data-answer="on">On the cover</button>
          <button type="button" class="btn btn-outline-secondary" data-answer="off">Not on the cover</button>
        </div>
        <div id="quiz-feedback" class="d-none" aria-live="polite">
          <p id="quiz-verdict" class="fs-5 fw-semibold mb-2"></p>
          <p id="quiz-explain"></p>
          <div class="d-flex flex-wrap gap-2">
            <a id="quiz-link" class="btn btn-outline-secondary btn-sm" href="#">View full record</a>
            <button type="button" id="quiz-next" class="btn btn-primary btn-sm">Next cover</button>
          </div>
        </div>
      </div>
    </div>
  </div>
</div>

<div id="quiz-results" class="card my-4 d-none">
  <div class="card-body text-center">
    <h3>Your score: <span id="quiz-score"></span></h3>
    <p class="fs-5">DC put the new hero on the cover <strong>6 of 9 times</strong> in the Golden Age and <strong>4 of 5 times</strong> in the Silver Age. Every debut that missed its cover was a backup feature.</p>
    <p><a href="{{ '/about.html' | relative_url }}">Read the full findings</a> or browse the <a href="{{ '/subjects.html' | relative_url }}">Subjects</a> page.</p>
    <button type="button" id="quiz-restart" class="btn btn-primary">Play again</button>
  </div>
</div>

<script>
(function () {
  var items = [
    {% for item in quiz %}{
      "id": {{ item.objectid | jsonify }},
      "title": {{ item.title | jsonify }},
      "year": {{ item.date | slice: 0, 4 | jsonify }},
      "character": {{ item.character | replace: ";", " and" | jsonify }},
      "img": {{ item.filename | prepend: '/objects/' | relative_url | jsonify }},
      "on": {% if item.subject contains 'Debut not on cover' %}false{% else %}true{% endif %},
      "description": {{ item.description | jsonify }}
    }{% unless forloop.last %},{% endunless %}{% endfor %}
  ];
  var itemBase = {{ '/item.html?id=' | relative_url | jsonify }};
  var order = [], pos = 0, score = 0, answered = false;
  var el = function (id) { return document.getElementById(id); };

  function shuffle(a) {
    for (var i = a.length - 1; i > 0; i--) {
      var j = Math.floor(Math.random() * (i + 1)), t = a[i]; a[i] = a[j]; a[j] = t;
    }
    return a;
  }

  function show() {
    var it = items[order[pos]];
    answered = false;
    el('quiz-progress').textContent = 'Cover ' + (pos + 1) + ' of ' + order.length + ' · Score ' + score;
    el('quiz-cover').src = it.img;
    el('quiz-cover').alt = 'Cover of ' + it.title;
    el('quiz-title').textContent = it.title;
    el('quiz-year').textContent = it.year;
    el('quiz-question').innerHTML = 'Does <strong>' + it.character + '</strong> appear on this cover?';
    el('quiz-feedback').classList.add('d-none');
    el('quiz-buttons').classList.remove('d-none');
  }

  function answer(choice) {
    if (answered) return;
    answered = true;
    var it = items[order[pos]];
    var correct = (choice === 'on') === it.on;
    if (correct) score++;
    el('quiz-verdict').textContent = (correct ? 'Correct! ' : 'Not quite. ') +
      it.character + (it.on ? ' made the cover.' : ' did not make the cover.');
    el('quiz-explain').textContent = it.description;
    el('quiz-link').href = itemBase + it.id;
    el('quiz-next').textContent = pos === order.length - 1 ? 'See my score' : 'Next cover';
    el('quiz-progress').textContent = 'Cover ' + (pos + 1) + ' of ' + order.length + ' · Score ' + score;
    el('quiz-buttons').classList.add('d-none');
    el('quiz-feedback').classList.remove('d-none');
  }

  function start() {
    order = shuffle(items.map(function (_, i) { return i; }));
    pos = 0; score = 0;
    el('quiz-results').classList.add('d-none');
    el('quiz').classList.remove('d-none');
    show();
  }

  document.querySelectorAll('#quiz-buttons button').forEach(function (b) {
    b.addEventListener('click', function () { answer(b.getAttribute('data-answer')); });
  });
  el('quiz-next').addEventListener('click', function () {
    pos++;
    if (pos < order.length) { show(); return; }
    el('quiz').classList.add('d-none');
    el('quiz-score').textContent = score + ' / ' + order.length;
    el('quiz-results').classList.remove('d-none');
  });
  el('quiz-restart').addEventListener('click', start);
  start();
})();
</script>
