# Design System / Style Guide

A clean, modern design system and style guide built with pure HTML and CSS. This single-page reference provides a comprehensive visual language for building consistent, beautiful user interfaces.

## 🎨 Features

- **Color Palette**: Complete color system with primary, accent, semantic (success/warning/danger), and neutral colors
- **Typography**: Three font families (Inter for sans-serif, Merriweather for serif, Roboto Mono for code)
- **Text Styles**: Pre-configured heading hierarchy and text element styles
- **Components**: Ready-to-use UI components including buttons, form controls, and alerts
- **Design Tokens**: CSS custom properties for consistent theming
- **Responsive Design**: Mobile-friendly grid system with breakpoints
- **Accessibility**: Skip navigation link and ARIA labels included

## 📁 Project Structure

```
Design System - Style Guide/
├── index.html      # Main style guide page with all components
├── styles.css      # Complete CSS with design tokens and component styles
└── README.md       # Project documentation
```

## 🚀 Getting Started

1. **View the Style Guide**: Simply open `index.html` in your browser
2. **Navigate Sections**: Use the navigation menu to jump to:
   - Colors
   - Fonts (Typography)
   - Text Styles
   - Components
   - Design Tokens

## 🎯 Usage

### Using the Design Tokens

Copy the CSS variables from the "Design Tokens & Usage" section into your project's main stylesheet:

```css
:root {
  /* Colors */
  --brand-500: #387BFF;
  --brand-700: #1A49B3;
  --accent-500: #FF5C7A;
  /* ... additional tokens */
}
```

### Implementing Components

1. Review the component examples in the "Components" section
2. Copy the relevant HTML structure
3. Apply the corresponding CSS classes
4. Customize colors and spacing using the design tokens

### Customizing the Design System

1. **Colors**: Update the color values in the `:root` selector in `styles.css`
2. **Typography**: Replace the Google Fonts import in `index.html` with your preferred fonts
3. **Spacing**: Adjust the spacing scale variables (`--space-1` through `--space-12`)
4. **Components**: Modify or add new components in the Components section

## 🔧 Technical Details

### Dependencies
- **Google Fonts**: Inter, Merriweather, and Roboto Mono (loaded via CDN)
- No JavaScript required
- No build process needed

### Browser Support
- Modern browsers (Chrome, Firefox, Safari, Edge)
- CSS Grid and Flexbox support required
- CSS Custom Properties (CSS Variables) support required

### Responsive Breakpoints
- Desktop: > 960px (3-column grid)
- Tablet: 640px - 960px (2-column grid)
- Mobile: < 640px (single column)

## 🎨 Color System

### Brand Colors
- **Primary (Brand 500)**: `#387BFF` - Main actions, links, highlights
- **Primary Dark (Brand 700)**: `#1A49B3` - Hover states, focus rings

### Semantic Colors
- **Success**: `#22C55E` - Positive feedback, confirmations
- **Warning**: `#F59E0B` - Cautions, non-critical alerts
- **Danger**: `#EF4444` - Errors, destructive actions

### Neutral Colors
- **Text Strong**: `#0F172A` - Primary text on light backgrounds
- **Surface**: `#FFFFFF` - Cards, panels, sheets
- **Background**: `#F8FAFC` - Page background

## 📐 Typography Scale

The design system uses a modular type scale:
- `--step-5`: 3rem (Display text)
- `--step-4`: 2.5rem (Page titles/h1)
- `--step-3`: 2rem (Section headings/h2)
- `--step-2`: 1.5rem (Subheadings/h3)
- `--step-1`: 1.25rem (Lead paragraphs)
- `--step-0`: 1rem (Body text)
- `--step--1`: 0.889rem (Small text)
- `--step--2`: 0.79rem (Helper text)

## 💡 Best Practices

1. **Consistency**: Always use design tokens instead of hard-coded values
2. **Accessibility**: Maintain proper heading hierarchy and color contrast
3. **Responsive**: Test components across different screen sizes
4. **Documentation**: Update this style guide when adding new components or patterns
5. **Semantic HTML**: Use appropriate HTML elements for better accessibility

## 🛠️ Extending the System

To add new components:
1. Create a new card in the Components section of `index.html`
2. Add corresponding styles to `styles.css`
3. Use existing design tokens for consistency
4. Document usage guidelines

## 📄 License

This style guide is provided as a template for building consistent UIs. Feel free to customize and use in your projects.

## 🤝 Contributing

To improve this design system:
1. Keep changes consistent with existing patterns
2. Test across different browsers and devices
3. Update documentation when adding features
4. Follow the established naming conventions

---

Built with ♥ using only HTML & CSS