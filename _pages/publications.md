---
layout: page
permalink: /publications/
title: 发表著作 Publications
description: Publications and preprints by Senhan Yao.
nav: true
nav_order: 2
---

<style>
.post:has(#publication-search) > .post-header > .post-description {
  display: none;
}
#publication-search {
  --search-muted: color-mix(in srgb, var(--global-text-color) 67%, var(--global-bg-color));
  display: flex;
  align-items: center;
  width: 100%;
  max-width: 26rem;
  min-height: 2.875rem;
  margin-top: 1.25rem;
  padding-left: 0.9rem;
  border: 1px solid var(--global-divider-color);
  border-color: color-mix(in srgb, var(--global-text-color) 23%, var(--global-bg-color));
  border-radius: 0.5rem;
  background: var(--global-bg-color);
  color: var(--global-text-color);
}
#publication-search:focus-within {
  border-color: var(--global-theme-color);
  outline: 2px solid color-mix(in srgb, var(--global-theme-color) 24%, transparent);
}
#publication-search .search-icon {
  position: relative;
  flex: 0 0 0.75rem;
  height: 0.75rem;
  margin: 0 0.8rem 0.15rem 0;
  border: 1.5px solid currentColor;
  border-radius: 50%;
  color: var(--search-muted, var(--global-text-color-light));
}
#publication-search .search-icon::after {
  position: absolute;
  top: 0.52rem;
  left: 0.52rem;
  width: 0.38rem;
  height: 1.5px;
  border-radius: 1px;
  background: currentColor;
  content: "";
  transform: rotate(45deg);
  transform-origin: left center;
}
#publication-search input {
  flex: 1;
  min-width: 0;
  min-height: 2.75rem;
  padding: 0 0.75rem 0 0;
  border: 0;
  outline: 0;
  background: transparent;
  color: inherit;
  font: inherit;
}
#publication-search input::placeholder,
#publication-search output {
  color: var(--search-muted, var(--global-text-color-light));
  opacity: 1;
}
#publication-search input::-webkit-search-cancel-button {
  display: none;
}
#publication-search output {
  font-size: 0.8125rem;
  white-space: nowrap;
}
#publication-search button {
  flex: 0 0 2.75rem;
  min-height: 2.75rem;
  padding: 0;
  border: 0;
  border-radius: 0.45rem;
  background: transparent;
  color: var(--global-text-color-light);
  font: inherit;
  font-size: 1.35rem;
  cursor: pointer;
}
#publication-search button:focus-visible {
  outline: 2px solid var(--global-theme-color);
  outline-offset: -4px;
}
#publication-list h2.bibliography {
  display: flex;
  align-items: center;
  gap: 0.625rem;
  margin: 0 0 1.25rem;
  padding: 0;
  border: 0;
  color: var(--global-text-color-light);
  font-size: 1.4rem;
  font-weight: 300;
}
#publication-list h2.bibliography::before {
  flex: 1;
  border-top: 1px solid var(--global-divider-color);
  content: "";
}
#publication-search[hidden],
#publication-search [hidden],
#publication-list [hidden] {
  display: none !important;
}
@media (max-width: 575.98px) {
  #publication-search input { font-size: 1rem; }
  #publication-list ol.bibliography > li > .row { flex-wrap: nowrap; }
  #publication-list .row > .col-sm-2 { flex: 0 0 5.75rem; padding-right: 0; }
  #publication-list .row > .col-sm-2:not(:has(> *)) { display: none; }
  #publication-list .preview { min-width: 0; max-width: 4.5rem; }
  #publication-list .abbr .badge { padding-inline: 0.625rem; }
  #publication-list .row > [id] { min-width: 0; overflow-wrap: anywhere; }
}
</style>

<div id="publication-search" role="search" aria-label="搜索论文 · Search publications" hidden>
  <span class="search-icon" aria-hidden="true"></span>
  <input type="search" aria-label="搜索论文 · Search publications" aria-controls="publication-list"
    placeholder="搜索论文 · Search publications" autocomplete="off">
  <output role="status" aria-atomic="true"></output>
  <button type="button" aria-label="清除搜索 · Clear search" hidden>×</button>
</div>

<div class="publications" id="publication-list">

{% bibliography %}

</div>

<p id="publication-empty" hidden>没有匹配的论文 · No matching publications</p>

<script>
(() => {
  const search = document.getElementById("publication-search");
  const input = search.querySelector("input");
  const status = search.querySelector("output");
  const clear = search.querySelector("button");
  const empty = document.getElementById("publication-empty");

  const normalize = (text) => text.normalize("NFKD").toLowerCase()
    .replace(/[\u0300-\u036f]/g, "")
    .replace(/[φϕ]/g, "phi")
    .replace(/[^\p{L}\p{N}]+/gu, " ")
    .trim();

  const groups = [...document.querySelectorAll("#publication-list > ol.bibliography")].map((list) => ({
    list,
    heading: list.previousElementSibling,
    papers: [...list.children].map((item) => ({
      item,
      text: normalize([...item.querySelectorAll(".title, .author, .periodical, .abbr .badge")]
        .map((field) => field.textContent).join(" "))
    }))
  }));

  if (!groups.length) return;

  function filter() {
    const query = normalize(input.value);
    const tokens = query ? query.split(" ") : [];
    let total = 0;

    for (const { list, heading, papers } of groups) {
      let matches = 0;
      for (const { item, text } of papers) {
        item.hidden = !tokens.every((token) => text.includes(token));
        if (!item.hidden) matches += 1;
      }
      list.hidden = matches === 0;
      if (heading?.matches("h2.bibliography")) heading.hidden = list.hidden;
      total += matches;
    }

    status.textContent = query ? total + (total === 1 ? " result" : " results") : "";
    clear.hidden = !input.value;
    empty.hidden = !query || total !== 0;
  }

  input.addEventListener("input", filter);
  clear.addEventListener("click", () => {
    input.value = "";
    filter();
    input.focus();
  });
  filter();
  search.hidden = false;
})();
</script>
