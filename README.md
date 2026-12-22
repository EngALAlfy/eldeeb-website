# Eldeeb Website (Company Website)

> [!NOTE]
> This is an older personal project, shared publicly as-is and free for anyone to use or learn from. It is no longer updated or maintained, and it does not reflect my current skills or the standard of my professional work, so please do not use it to evaluate me.

A company website for a construction contractor, built with Vue 2. It presents the company, groups its completed projects into categories and shows a photo gallery for each project.

## Tech stack
- Vue 2, Vue Router 3, Vuex 3
- Vue CLI 4 (Babel)
- Bootstrap, jQuery, Owl Carousel, Font Awesome, Ionicons

## Features
- Pages: home, about, contact, project categories and single project
- Dynamic routes `/works/:id` (category) and `/project/:work/:id` (project)
- Project categories and projects defined in a shared mixin (`src/mixins/index.js`)
- Project images loaded by folder convention, with a fallback image when one is missing
- Arabic content and a custom 404 page

## Getting started
```bash
npm install
npm run serve
```
Build for production with `npm run build`.
