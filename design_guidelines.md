# Design Guidelines: AI-Powered Dashboard Builder

## Design Approach

**Selected Approach**: Design System (Fluent Design) with inspiration from Linear, Retool, and Grafana

**Rationale**: This is a utility-focused, data-dense productivity tool where efficiency, clarity, and consistency are paramount. The interface must prioritize information hierarchy and usability over decorative elements.

**Core Principles**:
- Data-first: Visualizations and content take center stage
- Efficient workflows: Minimize clicks, maximize productivity
- Scannable layouts: Clear visual hierarchy for quick comprehension
- Progressive disclosure: Complexity revealed as needed

---

## Typography

**Font Stack**: Inter (primary), JetBrains Mono (code/data)

**Hierarchy**:
- Page titles: text-2xl, font-semibold (32px)
- Section headers: text-lg, font-semibold (20px)
- Widget titles: text-base, font-medium (16px)
- Body text: text-sm (14px)
- Captions/labels: text-xs (12px)
- Code/SQL: font-mono, text-sm

**Line Heights**: leading-tight for headers, leading-relaxed for body content

---

## Layout System

**Spacing Primitives**: Tailwind units of 1, 2, 4, 6, 8, 12, 16

**Application Structure**:
- Left sidebar: w-64 (256px), fixed position, full height navigation
- Top toolbar: h-14 (56px), sticky, contains actions and context
- Main canvas: flex-1, p-6, scrollable workspace area
- Right panel: w-80 (320px), collapsible, property/customization panel

**Grid System**:
- Dashboard canvas: 12-column grid with gap-4
- Widget containers: Draggable cards with rounded-lg borders
- Responsive breakpoints: Collapse sidebar at md, stack panels at lg

---

## Component Library

### Navigation & Layout

**Sidebar Navigation**:
- Fixed left panel with hierarchical menu
- Icons + labels for main items (p-3 per item)
- Active state with subtle background highlight
- Collapsible sections for data sources, dashboards, templates

**Top Toolbar**:
- Left: Breadcrumb navigation and dashboard title
- Center: View mode toggles (Edit/Preview)
- Right: Export, Share, Settings icons with tooltips

**Canvas Area**:
- Infinite scrollable workspace
- Grid overlay (optional toggle) for alignment
- Zoom controls in bottom-right corner
- Empty state with "Add Widget" CTA when blank

### Data Visualization Widgets

**Widget Container Structure**:
- Card with shadow-sm, rounded-lg, border
- Header: Title (left), menu icon (right), drag handle
- Body: p-4 for content area
- Minimum sizes: 4x4 grid units, resizable handles on corners

**Chart Types**:
- Line/Area charts: Full-width with axis labels, hover tooltips
- Bar/Column charts: Grouped or stacked with legend
- Pie/Donut: Centered with percentage labels
- Metrics cards: Large number (text-4xl) with trend indicator
- Tables: Sticky header, zebra striping, sortable columns
- KPI panels: Icon, value, change percentage with directional arrow

### AI Query Builder

**Interface Layout**:
- Two-panel split view (gap-4)
- Left: Natural language input textarea (h-32, rounded-md)
- Right: Generated SQL preview with syntax highlighting
- Bottom bar: "Generate Query" button, loading state, error feedback

**Query Input**:
- Placeholder: "Describe what data you want to see..."
- Auto-expanding textarea (min-h-32, max-h-64)
- Character count in bottom-right
- Keyboard shortcut hint (Cmd+Enter)

**Generated Output**:
- Code block with JetBrains Mono font
- Copy button in top-right corner
- Edit toggle to switch to manual mode
- Run query button (primary CTA)

### Data Source Connections

**Connection Panel**:
- Grid of connection cards (grid-cols-2, gap-4)
- Each card: Icon, name, connection status badge
- Add connection button: Prominent, dashed border
- Connection modal: Tabbed interface for different sources

**File Upload**:
- Drag-and-drop zone (border-2, border-dashed, p-8)
- File type icons and size limits
- Upload progress bar when active
- Preview table showing first 10 rows after upload

### Customization Panel (Right Sidebar)

**Structure**:
- Collapsible sections with chevron icons
- Section spacing: space-y-6
- Form controls: Full-width inputs with labels above

**Sections**:
1. Widget Settings: Type selector, title input
2. Data Configuration: Source dropdown, field mapping
3. Visualization Options: Chart type, axis settings, colors
4. Filters: Add filter button, filter chips with remove icons
5. Advanced: Refresh interval, cache settings

**Form Controls**:
- Dropdowns: Compact, searchable when 10+ options
- Toggle switches: For boolean options
- Color pickers: Preset palette with custom option
- Number inputs: Steppers for precise control

### Dashboard Actions

**Export Modal**:
- Format selection: Radio buttons for PDF/PNG/JSON
- Settings panel: Page size, orientation for PDF
- Preview pane showing export result
- Primary "Download" button

**Share Dialog**:
- Toggle: Public link vs. specific users
- Permission dropdown: View/Edit/Admin
- Copy link button with success feedback
- Expiration date picker

---

## Interaction Patterns

**Drag-and-Drop**:
- Widget ghost outline during drag (opacity-50)
- Drop zones highlight with border-dashed
- Snap-to-grid behavior with visual feedback
- Undo/redo stack for layout changes

**Loading States**:
- Skeleton screens for widgets loading data
- Shimmer animation on placeholder elements
- Progress indicators for long operations (AI query generation)
- Disable interactions during processing

**Empty States**:
- Centered icon + heading + description
- Single primary CTA button
- Subtle background illustration
- Contextual help text for guidance

**Notifications**:
- Toast messages: Bottom-right, slide-in animation
- Auto-dismiss after 5 seconds
- Action buttons for important notifications
- Error states with red accent, success with green

---

## Responsive Behavior

**Desktop (lg+)**: Full three-panel layout
**Tablet (md)**: Collapse right panel, slide-out drawer
**Mobile**: Stack everything, bottom sheet for customization

---

## Images

No hero images needed. Focus on:
- Empty state illustrations (simple, minimal line art)
- Data source logos in connection cards
- Widget type icons in add menu
- Tutorial screenshots in onboarding tooltips