# Democratic Public Finance: A Presentation for UK Policy Makers

A reveal.js presentation examining the institutional mechanics of UK government expenditure, revenue collection, and debt issuance, with implications for fiscal policy reform.

## Overview

This presentation synthesises recent academic research on UK public finance, particularly the groundbreaking institutional analysis by Berkeley et al. (2025), to provide an evidence-based framework for understanding how government spending actually works.

### Key Themes

1. **The Self-Financing State** - How UK government expenditure is financed through money creation via the Consolidated Fund
2. **Government Debt** - The actual purpose and function of gilt issuance in the current monetary system
3. **Real vs Perceived Constraints** - Evidence-based assessment of fiscal constraints
4. **Democratic Public Finance** - A framework for policy reform based on accurate understanding of public finance

## Viewing the Presentation

### Option 1: GitHub Pages (Recommended)

Simply visit: `https://[your-username].github.io/[repo-name]/`

### Option 2: Local Development

1. Clone this repository:
   ```bash
   git clone https://github.com/[your-username]/[repo-name].git
   cd [repo-name]
   ```

2. Serve locally using any static server:
   ```bash
   # Using Python
   python -m http.server 8000

   # Using Node.js (npx)
   npx serve

   # Using PHP
   php -S localhost:8000
   ```

3. Open `http://localhost:8000` in your browser

## Navigation

- **Arrow keys** or **Space**: Navigate between slides
- **Escape**: Overview mode
- **S**: Speaker notes (if enabled)
- **F**: Fullscreen mode
- **O** or **Escape**: Overview mode

## Project Structure

```
dpf-presentation/
├── index.html          # Main presentation file
├── css/
│   └── custom.css      # Custom styling
├── README.md           # This file
└── LICENSE             # License information
```

## Customisation

### Modifying Content

Edit `index.html` to modify slide content. Each `<section>` element represents a slide or vertical slide group.

### Styling

Modify `css/custom.css` to change:
- Colour scheme (CSS variables at the top)
- Typography
- Layout components
- Animation effects

### Reveal.js Configuration

The reveal.js configuration is at the bottom of `index.html`:

```javascript
Reveal.initialize({
    hash: true,
    slideNumber: 'c/t',
    // ... other options
});
```

See [reveal.js documentation](https://revealjs.com/config/) for all configuration options.

## Deploying to GitHub Pages

1. Push to your GitHub repository
2. Go to Settings → Pages
3. Select "Deploy from a branch"
4. Choose `main` branch and `/ (root)` folder
5. Save and wait for deployment

## Key References

### Primary Source

**Berkeley, A., Ryan-Collins, J., Tye, R., Voldsgaard, A., & Wilson, N.** (2025). The Self-Financing State: An Institutional Analysis of Government Expenditure, Revenue Collection and Debt Issuance Operations in the United Kingdom. *Journal of Economic Issues*, 59(3), 852-880. [DOI: 10.1080/00213624.2025.2533726](https://doi.org/10.1080/00213624.2025.2533726)

### Legislation

- Exchequer and Audit Departments Act 1866
- Finance Act 1954
- National Loans Act 1968
- Bank of England Act 1998

### Official Publications

- HM Treasury Consolidated Fund Annual Reports
- Debt Management Office Annual Reviews
- Bank of England Sterling Monetary Framework

### Academic Literature

- Bell, S. (2000). Do Taxes and Bonds Finance Government Spending? *Journal of Economic Issues*
- Desan, C. (2014). *Making Money: Coin, Currency, and the Coming of Capitalism*
- Fullwiler, S.T. (2020). When the Interest Rate on the National Debt Is a Policy Variable
- Keynes, J.M. (1930). *A Treatise on Money*
- Wray, L.R. (1998). *Understanding Modern Money*

## Licence

This presentation is provided for educational and policy discussion purposes.

## Acknowledgements

- Built with [reveal.js](https://revealjs.com/)
- Typography: Cormorant Garamond & Source Sans 3 (Google Fonts)
- Research based on Freedom of Information requests to HM Treasury, Bank of England, and Debt Management Office

---

*For questions or feedback, please open an issue on GitHub.*