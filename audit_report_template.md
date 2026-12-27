# Website audit report

Site audited: Rishitha- personal portfolio  Date:26 December 2026 Tool: Lighthouse in Chrome DevTools, mobile mode

## Scores
| Category | Before | After |
|---|---|---|
| Performance |100 |100 |
| Accessibility |100 |100 |
| Best Practices |96 |96 |
| SEO |91 |91 |

Run Lighthouse 2-3 times and use the middle result: scores move a little between runs. Use an Incognito window so
browser extensions do not affect the result.

## Issues found (at least 6)

| # | Issue | What it means, in your own words | Fix | Fixed? |
|---|---|---|---|---|
| 1 | Render-blocking requests | Some files delay page display. | Reduce or defer unnecessary CSS and JavaScript. | No |
| 2 | Improve image delivery | Images use more data than necessary. | Resize and compress images; use WebP. | No |
| 3 | Reduce unused JavaScript | Some JavaScript code is not needed. | Remove unnecessary JavaScript code. | No |
| 4 | Avoid long main-thread tasks | Some tasks take too long and can delay page interaction. | Break long tasks into smaller tasks. | No |
| 5 | HTML5 landmark elements | Landmarks help screen-reader users navigate sections. | Use header, nav, main and footer elements. | Yes |
| 6 | Custom controls have associated labels | Interactive controls should have clear labels. | Add labels to custom controls. | Not applicable |

Common fixes: resize images to the size they are shown at and convert them to WebP; add width and height to every img;
loading="lazy" for images below the first screen; fix low-contrast text; add a <title> and a meta description; give
every link and button a clear name.

## Keyboard and WAVE checks
- Tab through the whole page: Yes, all links are reachable.
- Focus always visible: Yes.
- WAVE errors found before / after: 0 / 0.
- WAVE alerts found before / after: 3 / 0.

## Summary
The portfolio website achieved good Lighthouse scores in all four categories. Performance and Accessibility scored 100, Best Practices scored 96, and SEO scored 91. The WAVE redundant-link alert was addressed, and keyboard navigation was tested successfully. Some performance improvements, such as image compression and reducing unused JavaScript, can be considered next. Further manual accessibility testing is also recommended.
