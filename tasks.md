# Implementation Plan: Women Job Skills App

## Overview

Implement a single `index.html` file at the workspace root containing all HTML, CSS, and JavaScript. The app uses a vanilla JS module pattern (`App` IIFE) with sub-modules for Data, State, Storage, Render, Filter, Nav, and Events. No frameworks, no build tools, no external dependencies.

## Tasks

- [x] 1. Scaffold the single HTML file structure
  - Create `index.html` at the workspace root with `<!DOCTYPE html>`, `<head>` (meta viewport, charset, title), an empty `<style>` block, `<body>` with semantic landmark elements (`<nav>`, `<main>`, `#detail-view`), four `<section>` elements (`#section-home`, `#section-jobs`, `#section-skills`, `#section-saved`), and a `<script>` block containing the `App` IIFE skeleton with empty sub-module stubs and `App.init()` call
  - Use semantic HTML: `<nav>`, `<main>`, `<section>`, `<article>`, `<button>` throughout
  - _Requirements: 1.1, 9.5, 10.1, 10.4_

- [x] 2. Implement the Data module
  - [x] 2.1 Add Job data array with 10+ entries
    - Define `Data.jobs` array inside the IIFE with at least 10 job objects matching the Job schema (`id`, `title`, `company`, `location`, `type`, `description`, `requirements`, `featured`)
    - Cover a variety of industries, locations, and types (Full-time, Part-time, Remote); mark at least 3 as `featured: true`
    - _Requirements: 4.2_
  - [x] 2.2 Add Course data array with 10+ entries
    - Define `Data.courses` array with at least 10 course objects matching the Course schema (`id`, `title`, `provider`, `category`, `duration`, `description`, `enrollUrl`, `featured`)
    - Cover all five categories (Technology, Business, Healthcare, Creative, Other); mark at least 3 as `featured: true`
    - _Requirements: 5.2_

- [x] 3. Implement the State and Storage modules
  - [x] 3.1 Implement the State object
    - Define `State` with all fields: `activeSection` (default `"home"`), `jobSearch` (default `""`), `courseSearch` (default `""`), `jobFilter` (default `"All"`), `courseFilter` (default `"All"`), `detailItem` (default `null`), `detailType` (default `null`), `saved: { jobs: new Set(), courses: new Set() }`
    - _Requirements: 10.2_
  - [x] 3.2 Implement the Storage module
    - Implement `Storage.KEY`, `Storage.load()` (reads and JSON-parses `wjsa_saved` from localStorage, returns `{ jobs: [], courses: [] }` on any error or missing key), and `Storage.save(saved)` (serializes Sets to arrays and writes to localStorage), both wrapped in try/catch
    - _Requirements: 8.3, 8.4_
  - [ ]* 3.3 Write property test for localStorage persistence round-trip (Property 11)
    - **Property 11: localStorage persistence round-trip**
    - **Validates: Requirements 8.3, 8.4**

- [x] 4. Implement the Render module
  - [x] 4.1 Implement `Render.card(item, type)`
    - Return an `<article>` HTML string containing title, secondary info (company or provider), tertiary info (location or category), and a bookmark `<button>` with `data-id`, `data-type`, and correct `aria-label`; apply saved CSS class if item is in `State.saved`
    - _Requirements: 4.1, 5.1, 8.8, 9.3_
  - [ ]* 4.2 Write property test for card rendering required fields (Property 1)
    - **Property 1: Card renders required fields**
    - **Validates: Requirements 4.1, 5.1**
  - [x] 4.3 Implement `Render.cardList(items, type, containerId)`
    - Render a list of cards into the target container; if `items` is empty, render a "No results found" message element instead
    - _Requirements: 7.6_
  - [x] 4.4 Implement `Render.detail(item, type)`
    - Render the full detail overlay HTML: all item fields (job: title, company, location, type, description, requirements; course: title, provider, category, duration, description, enroll link), a close button, and a bookmark button in the correct saved/unsaved state
    - _Requirements: 6.1, 6.2, 6.3, 6.4, 6.5_
  - [ ]* 4.5 Write property test for detail view rendering all fields (Property 4)
    - **Property 4: Detail view renders all item fields**
    - **Validates: Requirements 6.1, 6.2**
  - [ ]* 4.6 Write property test for saved state reflected in detail view bookmark (Property 5)
    - **Property 5: Saved state reflected in detail view bookmark**
    - **Validates: Requirements 6.5**
  - [x] 4.7 Implement `Render.savedSection()`
    - Read `State.saved`, look up full job and course objects from `Data`, render saved jobs under a "Jobs" group and saved courses under a "Courses" group; if both sets are empty, render an encouraging empty-state message instead
    - _Requirements: 8.5, 8.6_
  - [ ]* 4.8 Write property test for saved section grouping (Property 12)
    - **Property 12: Saved section renders all saved items grouped by type**
    - **Validates: Requirements 8.5**
  - [ ]* 4.9 Write property test for empty saved list message (Property 13)
    - **Property 13: Empty saved list shows encouraging message**
    - **Validates: Requirements 8.6**
  - [x] 4.10 Implement `Render.home()`
    - Render the welcome message and description into `#section-home`, then render a horizontally scrollable row of featured Job_Cards and a horizontally scrollable row of featured Course_Cards
    - _Requirements: 3.2, 3.3, 3.4_
  - [x] 4.11 Implement section count display
    - After rendering card lists in Jobs and Skills sections, update the count element to show the total number of items in the current filtered result
    - _Requirements: 4.4, 5.4_
  - [ ]* 4.12 Write property test for section count matches data length (Property 3)
    - **Property 3: Section count matches data length**
    - **Validates: Requirements 4.4, 5.4**

- [ ] 5. Checkpoint — Ensure Render and Data modules are consistent
  - Ensure all tests pass, ask the user if questions arise.

- [x] 6. Implement the Filter module
  - [x] 6.1 Implement `Filter.apply(type)`
    - Filter `Data.jobs` or `Data.courses` by the current search query (case-insensitive match against title + company/location or title + provider/category) AND the active type/category filter; return the filtered array
    - _Requirements: 7.1, 7.2, 7.3, 7.4, 7.5, 7.8_
  - [ ]* 6.2 Write property test for search filtering by keyword (Property 6)
    - **Property 6: Search filters cards by keyword**
    - **Validates: Requirements 7.1, 7.2, 7.3, 7.8**
  - [ ]* 6.3 Write property test for filter panel filtering by type/category (Property 7)
    - **Property 7: Filter panel filters cards by type or category**
    - **Validates: Requirements 7.4, 7.5, 7.8**
  - [ ]* 6.4 Write property test for search clear restores full list (Property 8)
    - **Property 8: Search clear restores full list**
    - **Validates: Requirements 7.7**
  - [ ]* 6.5 Write property test for empty results shows no-results message (Property 9)
    - **Property 9: Empty results shows no-results message**
    - **Validates: Requirements 7.6**

- [x] 7. Implement the Nav module
  - [x] 7.1 Implement `Nav.goTo(sectionId)`
    - Update `State.activeSection`; remove `active` class from all `<section>` elements and add it to the target; update the NavBar active button; scroll the section to top; if navigating to `"saved"`, call `Render.savedSection()`
    - _Requirements: 2.2, 2.3, 11.1, 11.3_
  - [ ]* 7.2 Write property test for navigation shows exactly one section (Property 15)
    - **Property 15: Navigation shows exactly one section**
    - **Validates: Requirements 2.2**
  - [ ]* 7.3 Write property test for active nav item is highlighted (Property 16)
    - **Property 16: Active nav item is highlighted**
    - **Validates: Requirements 2.3**
  - [ ]* 7.4 Write property test for section scroll resets to top (Property 17)
    - **Property 17: Section scroll resets to top on navigation**
    - **Validates: Requirements 11.3**
  - [x] 7.5 Implement `Nav.openDetail(item, type)` and `Nav.closeDetail()`
    - `openDetail`: set `State.detailItem` and `State.detailType`, call `Render.detail(item, type)`, add `open` class to `#detail-view` to trigger slide-up CSS transition
    - `closeDetail`: clear `State.detailItem`/`State.detailType`, remove `open` class from `#detail-view`
    - _Requirements: 3.5, 4.3, 5.3, 6.3, 11.2_
  - [ ]* 7.6 Write property test for card click opens correct detail view (Property 2)
    - **Property 2: Card click opens correct detail view**
    - **Validates: Requirements 3.5, 4.3, 5.3**

- [x] 8. Implement the Events module
  - [x] 8.1 Implement nav button click handlers
    - Attach click listeners to all four NavBar `<button data-section>` elements; each calls `Nav.goTo(sectionId)`
    - _Requirements: 2.2_
  - [x] 8.2 Implement card click and bookmark toggle handlers (event delegation)
    - Use event delegation on each card list container; distinguish clicks on `.bookmark-btn` (toggle bookmark) vs. card body (open detail); for bookmark toggle: update `State.saved`, call `Storage.save()`, update bookmark button UI on all matching cards and in detail view if open
    - _Requirements: 4.3, 5.3, 8.1, 8.2, 8.7, 8.8_
  - [ ]* 8.3 Write property test for bookmark toggle round-trip (Property 10)
    - **Property 10: Bookmark toggle is a round-trip**
    - **Validates: Requirements 8.1, 8.2, 8.7**
  - [ ]* 8.4 Write property test for bookmark state consistent between card and detail view (Property 14)
    - **Property 14: Bookmark state consistent between card and detail view**
    - **Validates: Requirements 8.8**
  - [x] 8.5 Implement search input handlers
    - Attach `input` event listeners to the Jobs and Skills search inputs; on each event, update `State.jobSearch` or `State.courseSearch`, call `Filter.apply(type)`, and call `Render.cardList()` with the results; also update the count display
    - _Requirements: 7.1, 7.2, 7.3, 7.7_
  - [x] 8.6 Implement filter button click handlers
    - Attach click listeners to all filter buttons in Jobs and Skills sections; on click, update `State.jobFilter` or `State.courseFilter`, update active CSS class on filter buttons, call `Filter.apply(type)`, and call `Render.cardList()` with results
    - _Requirements: 7.4, 7.5, 7.9_
  - [x] 8.7 Implement detail close button handler
    - Attach click listener to the detail view close button; calls `Nav.closeDetail()`
    - _Requirements: 6.3_

- [ ] 9. Checkpoint — Ensure all modules are wired and tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [x] 10. Implement all CSS
  - [x] 10.1 Implement base styles and color palette
    - Define CSS custom properties for the color palette (empowering, professional aesthetic); set base typography (font-family, font-size, line-height); apply `box-sizing: border-box` reset; ensure body text contrast ratio ≥ 4.5:1
    - _Requirements: 1.1, 9.1, 9.2_
  - [x] 10.2 Implement responsive layout (mobile-first)
    - Mobile-first layout with `min-width: 768px` breakpoint; on mobile: full-width content, touch targets ≥ 44×44px; on desktop: content max-width 960px centered; bottom nav fixed on mobile, repositioned on desktop
    - _Requirements: 1.2, 1.3, 1.4, 2.4_
  - [x] 10.3 Implement NavBar styles
    - Style the `<nav>` as a fixed bottom bar on mobile with four equal-width buttons; active button visually highlighted; icons or emoji + label; on desktop, reposition to top or bottom as appropriate
    - _Requirements: 2.3, 2.4_
  - [x] 10.4 Implement card styles
    - Style `<article>` cards with padding, border-radius, shadow, and a bookmark button positioned in the top-right corner; horizontal scroll row for featured cards on Home section using `overflow-x: auto` and `display: flex`
    - _Requirements: 3.3, 3.4, 4.1, 5.1_
  - [x] 10.5 Implement detail overlay styles
    - Style `#detail-view` as `position: fixed; inset: 0` with `transform: translateY(100%)` default and `transform: translateY(0)` when `.open`; add `transition: transform 0.3s ease`; scrollable content area; close button clearly visible
    - _Requirements: 6.3, 11.2_
  - [x] 10.6 Implement section transition styles and focus indicators
    - Sections hidden by default (`display: none; opacity: 0`); active section (`display: block; opacity: 1`) with `transition: opacity 0.2s ease`; visible `:focus-visible` outline on all interactive elements
    - _Requirements: 9.4, 11.1_
  - [x] 10.7 Implement filter panel and search bar styles
    - Style the search input and filter button row; active filter button visually distinct (background/border change); filter buttons have adequate tap targets
    - _Requirements: 7.9, 1.3_

- [x] 11. Wire everything together with `App.init()`
  - Implement `App.init()`: call `Storage.load()` and populate `State.saved` Sets; call `Render.home()`; call `Render.cardList()` for Jobs and Skills sections with full data; render NavBar buttons; call `Events.init()` to attach all event listeners; call `Nav.goTo("home")` to set initial active state
  - _Requirements: 3.1, 8.4, 10.1, 10.3_

- [x] 12. Final checkpoint — Verify the complete file in a browser
  - Ensure all tests pass, ask the user if questions arise.
  - Manually verify in a browser: Home loads with featured rows, nav switches sections, search and filter work, bookmark persists across reload, detail view slides up and closes, Saved section groups items, empty states display correctly
  - _Requirements: all_

## Notes

- Tasks marked with `*` are optional and can be skipped for a faster MVP
- Each task references specific requirements for traceability
- Checkpoints ensure incremental validation at logical boundaries
- Property tests validate universal correctness properties; unit tests validate specific examples and edge cases
- All code lives in a single `index.html` — no separate `.js` or `.css` files
