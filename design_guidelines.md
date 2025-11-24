# Design Guidelines: Educational Math Menu Interface

## Design Approach
**Utility-Focused Educational Interface** - This is an educational application combining two PhET math simulations. The design prioritizes clarity, accessibility, and ease of navigation for students learning fractions.

## Core Design Principles
1. **Clarity First**: Clean, uncluttered interface that doesn't compete with educational content
2. **Student-Friendly**: Large, easy-to-click targets with clear labeling in Kazakh
3. **No Distractions**: Minimal decorative elements to keep focus on learning
4. **Immediate Access**: Direct navigation without unnecessary steps

## Layout Structure

### Menu Screen (Landing)
- **Centered vertical layout** with application title at top
- Two large, prominent topic cards stacked vertically
- Each card displays topic number and name clearly
- Generous spacing between cards (Tailwind: space-y-6)
- Maximum width container (max-w-2xl) centered on page
- Vertical padding for comfortable viewing (py-12 to py-16)

### Simulation View (iframe container)
- Full viewport height for immersive learning experience
- Sticky "Back to Menu" button positioned top-left
- iframe takes 100% width and height minus header space
- No borders or frames around iframe content

## Typography
**Font Stack**: System fonts for performance and familiarity
- Primary: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif
- Title: text-3xl to text-4xl, font-bold
- Topic Cards: text-xl to text-2xl, font-semibold
- Back Button: text-base, font-medium

**Hierarchy**:
- App Title: Largest, bold weight
- Topic Names: Medium-large, semibold
- Topic Numbers: Same size as name or slightly smaller
- Navigation: Standard readable size

## Spacing System
Use Tailwind spacing units: **4, 6, 8, 12, 16**
- Card padding: p-8
- Card margins: space-y-6
- Container padding: px-4 md:px-8
- Section spacing: py-12 to py-16

## Component Specifications

### Topic Selection Cards
- **Structure**: Interactive button/card elements (not links)
- **Size**: Full width of container, generous height (min-h-32)
- **Content**: Topic number + topic name on separate lines or same line with separator
- **Interaction**: Subtle scale on hover (transform: scale(1.02))
- **Border**: Rounded corners (rounded-xl)
- **Shadow**: Moderate elevation (shadow-lg)

### Back to Menu Button
- **Position**: Fixed or absolute top-left with margin (m-4)
- **Style**: Compact but clear, with arrow/back icon if using icon library
- **Text**: "← Менюге қайту" (Back to Menu)
- **Priority**: High visibility but non-intrusive

### Iframe Container
- **Dimensions**: 100vw width, calculated height (100vh - header height)
- **Border**: None
- **Overflow**: Hidden on parent, scrolling managed within iframe

## Navigation Flow
1. **Initial Load**: Show menu screen immediately (no splash)
2. **Topic Selection**: Click card → load corresponding HTML in iframe
3. **Return Navigation**: Back button → return to menu, unload iframe

## Responsive Behavior
- **Mobile (< 768px)**: Single column, full-width cards, reduced padding
- **Tablet/Desktop**: Same layout but with more generous spacing
- **Text scaling**: Maintain readability across all screen sizes

## Accessibility
- Semantic HTML elements (button, nav, main)
- Clear focus states on interactive elements
- Sufficient color contrast for text
- Keyboard navigation support
- ARIA labels where needed for screen readers

## Technical Constraints
- **No modifications** to original PhET HTML files
- Both files must load via iframe without conflicts
- Menu state should reset when returning from simulation
- Clean, maintainable HTML5 structure

## Animation (Minimal)
- Card hover: Subtle scale (0.2s ease)
- Page transitions: Optional fade (0.3s)
- No distracting animations that interfere with learning

This design creates a professional, focused educational interface that efficiently connects students to their math learning tools while maintaining the integrity of the original PhET simulations.