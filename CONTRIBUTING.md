# Contributing to Rotted

Thanks for wanting to contribute. This is a solo indie project but PRs are welcome for bug fixes, new features, and improvements to the apple decay system.

---

## Ground Rules

- Be respectful
- Keep PRs focused — one feature or fix per PR
- Test on mobile (390px width) before submitting
- Don't commit `.env` files or API keys — ever

---

## How to Contribute

### 1. Fork & clone
```bash
git clone https://github.com/YOUR_USERNAME/rotted.git
cd rotted
```

### 2. Create a branch
```bash
git checkout -b feature/your-feature-name
# or
git checkout -b fix/bug-description
```

### 3. Make your changes

The whole app lives in `src/index.html`. Key sections:

| Section | What it does |
|---|---|
| `APPLE_STAGES` array | Controls all 11 decay stages |
| `buildAppleSVG()` | Renders the SVG apple from stage data |
| `render()` | Updates gauge, screen time, grid, unlock bar |
| `analyzePhoto()` | Calls Anthropic API for AI verification |
| `LS` object | localStorage helpers |
| `screen-*` divs | Each screen (home, stats, friends, profile) |
| `goTo()` | Navigation between screens |

### 4. Test it
Open `src/index.html` in a browser. Check:
- [ ] Works on mobile width (390px)
- [ ] Apple stages transition correctly
- [ ] localStorage saves and loads
- [ ] Navigation between all 4 screens works
- [ ] No console errors

### 5. Commit with a clear message
```bash
git commit -m "feat: add X"
git commit -m "fix: Y not rendering correctly"
git commit -m "docs: update README"
git commit -m "style: improve decay stage 7 bruising"
```

Prefixes: `feat`, `fix`, `docs`, `style`, `refactor`, `chore`

### 6. Push and open a PR
```bash
git push origin feature/your-feature-name
```
Then open a pull request on GitHub with a description of what you changed and why.

---

## Ideas for Contributions

- 🍌 New fruit SVGs (Banana, Strawberry, Dragonfruit, etc.)
- 🎨 New decay visual details (more mold types, different crack patterns)
- 📱 Improve accessibility (ARIA labels, keyboard nav)
- 🌍 Internationalization (i18n)
- 🧪 Add unit tests for freshness calculation logic
- 🐛 Bug fixes (especially edge cases in the day reset logic)
- 📖 Better inline code documentation

---

## Questions?

Open a GitHub issue or reach out directly.
