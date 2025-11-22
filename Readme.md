# Developer Skills Portfolio Template

A **demo portfolio template** showcasing how to display technical skills with animated UI elements.
Built with vanilla HTML, CSS, and JavaScript.

> ⚠️ **Note:** This is a template project. The skills and stats shown are placeholder examples, not actual credentials.

## Live Demo

https://mehdi-dev-sudo.github.io/Professional-Skills-Portfolio/

---

## 📷 Screenshots

![Full Page](screenshot.png)

---

## What It Does

- Displays categorized skills with animated progress bars
- Floating background shapes with gradient animations
- Counter animations for statistics
- Scroll-triggered animations using IntersectionObserver
- Fully responsive layout

## Tech Stack

- HTML5, CSS3 (Grid/Flexbox), Vanilla JavaScript
- Font Awesome icons

## Quick Start
```bash
git clone https://github.com/Mehdi-dev-sudo/Professional-Skills-Portfolio.git
cd Professional-Skills-Portfolio
```
# Open index.html in browser

No build process required.

## Customization

**Replace placeholder skills** in HTML:
html
<div class="skill-item python">
  <span class="skill-name">Your Skill Name</span>
  <div class="skill-progress" data-width="85"></div>
</div>

**Update statistics** in the stats section:
html
<div class="stat-item">
  <span class="stat-number" data-target="13">0</span>
  <span class="stat-label">Your Metric</span>
</div>

**Change theme colors** in CSS `:root`:
css
--primary-gradient: linear-gradient(135deg, #667eea 0%, #764ba2 100%);

## Performance Considerations

- Multiple CSS animations may impact mobile performance
- Gradient background uses `background-size: 400% 400%` (heavy repaint)
- Consider reducing floating shapes count for better FPS on low-end devices

## Use Cases

- Personal portfolio template
- Skills showcase section for websites
- Learning project for CSS animations and IntersectionObserver API

## Browser Support

Modern browsers with CSS Grid and IntersectionObserver support (Chrome 51+, Firefox 55+, Safari 12.1+).

## License

MIT License - Free to use and modify for your own projects

## Contact

- GitHub: [@Mehdi-dev-sudo](https://github.com/Mehdi-dev-sudo)
- Email: mehdi.khorshidi9339@gmail.com
- Telegram: [@Mehdi_ds_KH](https://t.me/Mehdi_ds_KH)
