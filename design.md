# Design Document: Women Job Skills App

## Overview

A single HTML file application that helps women discover job opportunities and skill development resources. The app is built with plain HTML, CSS, and vanilla JavaScript — no frameworks, no build tools, no dependencies. Everything ships in one file.

The architecture follows a module pattern: a single top-level `App` namespace containing clearly separated sub-modules for data, state, storage, rendering, search/filter, navigation, and event handling. State is centralized in one object; all DOM updates are driven by state changes.

---

## Architecture

### Single-File Structure

```
index.html
├── <head>
│   └── <style> — all CSS, including responsive breakpoints and transitions
└── <body>
    ├── <nav> — NavBar (bottom on mobile, top on desktop)
    ├── <main>
    │   ├── #section-home   — Home section
    │   ├── #section-jobs   — Jobs section
    │   ├── #section-skills — Skills section
    │   └── #section-saved  — Saved section
    ├── #detail-view        — Detail overlay (hidden by default)
    └── <script>            — all JavaScript
```

### Module Pattern

All JavaScript lives inside an IIFE that exposes a single `App` object:

```js
const App = (() => {
  const Data    = { ... };  // static job/course data
  const State   = { ... };  // centralized mutable state
  const Storage = { ... };  // localStorage read/write
  const Render  = { ... };  // DOM rendering functions
  const Filter  = { ... };  // search + filter logic
  const Nav     = { ... };  // section switching + transitions
  const Events  = { ... };  // event listener setup
  return { init };
})();

App.init();
```

No other globals are created.

### Data Flow

```
User Interaction
      │
      ▼
Events module (click / input)
      │
      ▼
State mutation  ──►  Storage.save() (if saved list changed)
      │
      ▼
Render module (targeted DOM update)
```

State is the single source of truth. Render functions read from State and write to the DOM. No component holds its own state.

---

## Components and Interfaces

### NavBar

- Four `<button>` elements inside `<nav>` with `data-section` attributes
- Active item gets an `active` CSS class
- On click: calls `Nav.goTo(sectionId)`

### JobCard / CourseCard

Rendered as `<article>` elements. Both share a common card template function:

```js
Render.card(item, type)  // type: 'job' | 'course'
```

Each card includes:
- Title, secondary info (company/provider), tertiary info (location/category)
- Bookmark toggle button (`<button class="bookmark-btn" data-id data-type>`)
- Click handler on the card body opens Detail_View

### DetailView

A full-screen overlay (`position: fixed`) rendered by `Render.detail(item, type)`. Contains:
- All item fields (varies by type)
- Bookmark button (synced with card bookmark state)
- Close button that calls `Nav.closeDetail()`

### SearchBar

`<input type="search">` inside each section (Jobs, Skills). Fires `input` event → `Filter.apply()`.

### FilterPanel

Row of `<button>` elements with `data-filter` attributes. Active filter gets `active` class. Click → `Filter.apply()`.

### SavedSection

Rendered by `Render.savedSection()`. Reads `State.saved` and groups items into Jobs and Courses sub-lists.

---

## Data Models

### Job

```js
{
  id: String,           // unique, e.g. "job-001"
  title: String,
  company: String,
  location: String,
  type: "Full-time" | "Part-time" | "Remote",
  description: String,
  requirements: String,
  featured: Boolean     // shown on Home section
}
```

### Course

```js
{
  id: String,           // unique, e.g. "course-001"
  title: String,
  provider: String,
  category: "Technology" | "Business" | "Healthcare" | "Creative" | "Other",
  duration: String,     // e.g. "6 weeks"
  description: String,
  enrollUrl: String,
  featured: Boolean
}
```

### State

```js
{
  activeSection: "home" | "jobs" | "skills" | "saved",
  jobSearch: String,          // current jobs search query
  courseSearch: String,       // current skills search query
  jobFilter: String,          // active job type filter, default "All"
  courseFilter: String,       // active course category filter, default "All"
  detailItem: Object | null,  // currently open item
  detailType: "job" | "course" | null,
  saved: {
    jobs: Set<String>,        // job ids
    courses: Set<String>      // course ids
  }
}
```

### SavedList (localStorage schema)

```js
// key: "wjsa_saved"
{
  jobs: ["job-001", "job-003", ...],
  courses: ["course-002", ...]
}
```

---

## localStorage Integration Design

All persistence is handled by the `Storage` module:

```js
const Storage = {
  KEY: "wjsa_saved",

  load() {
    try {
      const raw = localStorage.getItem(this.KEY);
      if (!raw) return { jobs: [], courses: [] };
      return JSON.parse(raw);
    } catch {
      return { jobs: [], courses: [] };
    }
  },

  save(saved) {
    localStorage.setItem(this.KEY, JSON.stringify({
      jobs: [...saved.jobs],
      courses: [...saved.courses]
    }));
  }
};
```

On `App.init()`:
1. `Storage.load()` is called
2. Results are written into `State.saved` as Sets
3. All bookmark buttons are rendered with correct initial state

On every bookmark toggle:
1. `State.saved` is mutated
2. `Storage.save(State.saved)` is called immediately
3. Affected DOM elements are updated (card bookmark button + detail view if open)

---

## Navigation / Routing Logic

Section switching is handled by `Nav.goTo(sectionId)`:

```js
goTo(sectionId) {
  // 1. Update State.activeSection
  // 2. Remove 'active' class from all sections, add to target
  // 3. Update NavBar active item
  // 4. Scroll section content to top
  // 5. Re-render section content if needed (e.g. Saved section)
}
```

Detail view open/close:

```js
Nav.openDetail(item, type)  // sets State.detailItem, renders, shows overlay
Nav.closeDetail()           // clears State.detailItem, hides overlay
```

The detail overlay uses CSS `transform: translateY(100%)` when hidden and `translateY(0)` when visible, with a `transition: transform 0.3s ease` for the slide-up animation.

Section transitions use CSS:

```css
.section { display: none; opacity: 0; transition: opacity 0.2s ease; }
.section.active { display: block; opacity: 1; }
```

---

## Search and Filter Logic

The `Filter` module applies both search and filter simultaneously:

```js
const Filter = {
  apply(type) {
    // type: 'job' | 'course'
    const items = type === 'job' ? Data.jobs : Data.courses;
    const query = (type === 'job' ? State.jobSearch : State.courseSearch).toLowerCase();
    const activeFilter = type === 'job' ? State.jobFilter : State.courseFilter;

    return items.filter(item => {
      const matchesSearch = !query ||
        item.title.toLowerCase().includes(query) ||
        (type === 'job'
          ? item.company.toLowerCase().includes(query) || item.location.toLowerCase().includes(query)
          : item.provider.toLowerCase().includes(query) || item.category.toLowerCase().includes(query));

      const matchesFilter = activeFilter === 'All' ||
        (type === 'job' ? item.type === activeFilter : item.category === activeFilter);

      return matchesSearch && matchesFilter;
    });
  }
};
```

The `input` event on SearchBar and `click` on FilterPanel both:
1. Update the relevant State field
2. Call `Filter.apply(type)`
3. Call `Render.cardList(results, type)` to update the DOM

---

## State Management Approach

State is a plain object. There is no reactive framework — updates are explicit:

1. An event handler mutates one or more State fields
2. The handler calls the specific Render function(s) that depend on those fields
3. Render functions read from State and write to the DOM

This keeps the code predictable and easy to trace. The render functions are idempotent — calling them multiple times with the same state produces the same DOM.

```
State mutation → targeted Render call → DOM update
```

No full-page re-renders. Each Render function targets a specific container element.

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Card renders required fields

*For any* job in the jobs data set, its rendered card HTML should contain the job title, company name, and location. *For any* course in the courses data set, its rendered card HTML should contain the course title, provider name, and category.

**Validates: Requirements 4.1, 5.1**

---

### Property 2: Card click opens correct detail view

*For any* item (job or course), clicking its card should open the Detail_View and populate it with that specific item's data.

**Validates: Requirements 3.5, 4.3, 5.3**

---

### Property 3: Section count matches data length

*For any* section (Jobs or Skills), the count displayed in that section should equal the length of the corresponding data array.

**Validates: Requirements 4.4, 5.4**

---

### Property 4: Detail view renders all item fields

*For any* job, its Detail_View should contain the job title, company, location, type, description, and requirements. *For any* course, its Detail_View should contain the title, provider, category, duration, description, and an enroll link.

**Validates: Requirements 6.1, 6.2**

---

### Property 5: Saved state reflected in detail view bookmark

*For any* item that is in the saved list, opening its Detail_View should show the bookmark button in the saved (active) state.

**Validates: Requirements 6.5**

---

### Property 6: Search filters cards by keyword

*For any* keyword query entered in the Search_Bar, all displayed cards should contain that keyword in at least one of their searchable fields (title, company/provider, location/category). No card that does not match the keyword should appear in the results.

**Validates: Requirements 7.1, 7.2, 7.3, 7.8**

---

### Property 7: Filter panel filters cards by type or category

*For any* active filter value (other than "All"), all displayed cards should have a type or category that matches the active filter. No card with a non-matching type or category should appear.

**Validates: Requirements 7.4, 7.5, 7.8**

---

### Property 8: Search clear restores full list

*For any* search query, clearing the Search_Bar should result in the full unfiltered (and unfiltered-by-category, if filter is "All") list being displayed.

**Validates: Requirements 7.7**

---

### Property 9: Empty results shows no-results message (edge case)

*When* a search and filter combination produces zero matching items, the card list container should be empty and a "No results found" message element should be visible.

**Validates: Requirements 7.6**

---

### Property 10: Bookmark toggle is a round-trip

*For any* item, bookmarking it adds it to the saved list; bookmarking it again removes it from the saved list, returning the saved list to its prior state.

**Validates: Requirements 8.1, 8.2, 8.7**

---

### Property 11: localStorage persistence round-trip

*For any* saved list state, serializing it to localStorage and then deserializing it (as on app load) should produce an equivalent saved list with the same job and course IDs.

**Validates: Requirements 8.3, 8.4**

---

### Property 12: Saved section renders all saved items grouped by type

*For any* saved list containing a mix of jobs and courses, the Saved section should render all saved jobs under a "Jobs" group and all saved courses under a "Courses" group, with no items missing or duplicated.

**Validates: Requirements 8.5**

---

### Property 13: Empty saved list shows encouraging message (edge case)

*When* the saved list is empty, the Saved section should display an encouraging message element and no card elements.

**Validates: Requirements 8.6**

---

### Property 14: Bookmark state consistent between card and detail view

*For any* item, its bookmark button state in the card list and in the Detail_View should always reflect the same saved/unsaved state after any toggle operation.

**Validates: Requirements 8.8**

---

### Property 15: Navigation shows exactly one section

*For any* nav item clicked, exactly one section should have the `active` class and all other sections should not.

**Validates: Requirements 2.2**

---

### Property 16: Active nav item is highlighted

*For any* active section, the corresponding NavBar button should have the `active` CSS class, and no other NavBar button should have it.

**Validates: Requirements 2.3**

---

### Property 17: Section scroll resets to top on navigation

*For any* section navigated to, the section's scroll position should be 0 immediately after the navigation completes.

**Validates: Requirements 11.3**

---

## Error Handling

| Scenario | Handling |
|---|---|
| `localStorage` unavailable (private mode, quota exceeded) | `Storage.load()` and `Storage.save()` are wrapped in try/catch; app continues with in-memory state only |
| `localStorage` contains malformed JSON | `Storage.load()` catches parse errors and returns empty saved list |
| Card click on item not found in data | `Nav.openDetail()` guards against null item; no detail view opens |
| Search produces no results | `Filter.apply()` returns empty array; `Render.cardList()` shows "No results found" message |
| Saved section opened with empty list | `Render.savedSection()` renders the empty-state message |

---

## Testing Strategy

### Dual Testing Approach

Both unit tests and property-based tests are required. They are complementary:
- Unit tests verify specific examples, integration points, and edge cases
- Property tests verify universal correctness across many generated inputs

### Unit Tests (specific examples and edge cases)

- App loads and displays Home section by default (Req 3.1)
- NavBar renders exactly four items with correct labels (Req 2.1)
- Detail view contains a close button and a bookmark button (Req 6.3, 6.4)
- Empty saved list shows encouraging message (Property 13)
- Empty search results shows "No results found" (Property 9)
- `Storage.load()` returns empty list when localStorage is empty
- `Storage.load()` returns empty list when localStorage contains invalid JSON

### Property-Based Tests

Use a property-based testing library appropriate for vanilla JS (e.g., **fast-check**). Each property test runs a minimum of **100 iterations**.

Each test is tagged with a comment in the format:
`// Feature: women-job-skills-app, Property N: <property text>`

| Property | Test Description |
|---|---|
| P1 | Generate random job/course objects; assert rendered card HTML contains all required fields |
| P2 | Generate random item; simulate card click; assert detail view contains item's id/title |
| P3 | Generate random-length data arrays; assert displayed count equals array length |
| P4 | Generate random job/course; open detail view; assert all fields present in rendered HTML |
| P5 | Generate random item; add to saved list; open detail view; assert bookmark has saved class |
| P6 | Generate random keyword; assert all returned cards contain keyword in searchable fields |
| P7 | Generate random filter value; assert all returned cards match that filter |
| P8 | Generate random query; apply search; clear search; assert result count equals full data length |
| P10 | Generate random item; toggle bookmark twice; assert saved list is unchanged |
| P11 | Generate random saved list; serialize to localStorage; deserialize; assert lists are equal |
| P12 | Generate random mix of saved jobs and courses; assert saved section groups them correctly |
| P14 | Generate random item; toggle bookmark; assert card and detail view bookmark states match |
| P15 | Generate random nav item; click it; assert exactly one section has active class |
| P16 | Generate random nav item; click it; assert exactly one nav button has active class |
| P17 | Generate random section; navigate to it; assert scroll position is 0 |
