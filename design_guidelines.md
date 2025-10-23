# Student Management System - Design Guidelines

## Design Approach

**Selected Approach:** Design System - Material Design 3
**Justification:** This is a utility-focused, information-dense administrative application where efficiency, data clarity, and usability are paramount. Material Design provides excellent patterns for forms, tables, and dashboard layouts while maintaining professional aesthetics.

**Core Principles:**
- Data clarity and hierarchy above all
- Consistent, predictable interactions
- Efficient form workflows with clear validation
- Professional appearance suitable for educational institutions
- Scannable tables and organized information architecture

---

## Color Palette

### Light Mode
- **Primary:** 219 85% 35% (Deep Blue - professional, trustworthy)
- **Primary Variant:** 219 75% 45% (Lighter blue for hover states)
- **Secondary:** 150 45% 45% (Teal - for success states, paid fees)
- **Background:** 0 0% 98% (Off-white)
- **Surface:** 0 0% 100% (White cards/forms)
- **Error:** 0 70% 50% (Red for validation, overdue fees)
- **Warning:** 38 92% 50% (Orange for partial payments)
- **Text Primary:** 220 15% 20% (Near black)
- **Text Secondary:** 220 10% 45% (Gray)

### Dark Mode
- **Primary:** 219 75% 65% (Lighter blue for dark backgrounds)
- **Primary Variant:** 219 70% 55%
- **Secondary:** 150 40% 55%
- **Background:** 220 15% 12% (Dark blue-gray)
- **Surface:** 220 12% 16% (Elevated dark surface)
- **Error:** 0 65% 60%
- **Warning:** 38 85% 60%
- **Text Primary:** 0 0% 95%
- **Text Secondary:** 220 5% 70%

### Status Colors
- **Paid/Complete:** 150 45% 45% (Green)
- **Pending:** 38 92% 50% (Orange)
- **Overdue:** 0 70% 50% (Red)
- **Scholarship:** 250 60% 55% (Purple badge)

---

## Typography

**Font Families:**
- Primary: 'Inter' (Google Fonts) - Clean, highly readable for data-heavy interfaces
- Monospace: 'JetBrains Mono' - For roll numbers, employee IDs, numerical data

**Hierarchy:**
- Page Titles: font-bold text-3xl (30px)
- Section Headers: font-semibold text-xl (20px)
- Fieldset Legends: font-medium text-base (16px) uppercase tracking-wide
- Form Labels: font-medium text-sm (14px)
- Body/Input Text: font-normal text-base (16px)
- Table Headers: font-semibold text-sm (14px)
- Helper Text: font-normal text-xs (12px) text-secondary

---

## Layout System

**Spacing Primitives:** Use Tailwind units of **2, 4, 6, 8, 12, 16** consistently
- Card padding: p-6 or p-8
- Form field gaps: gap-4 or gap-6
- Section spacing: mb-8 or mb-12
- Button padding: px-6 py-2 or px-8 py-3

**Container Widths:**
- Login form: max-w-md (centered)
- Dashboard: max-w-7xl mx-auto
- Forms: max-w-5xl mx-auto
- Tables: w-full within max-w-7xl container

**Grid Patterns:**
- Dashboard cards: grid-cols-1 md:grid-cols-2 gap-6
- Form rows: grid-cols-1 md:grid-cols-2 gap-4
- Fee summary cards: grid-cols-2 md:grid-cols-4 gap-4

---

## Component Library

### Navigation & Headers
- **Top Navigation Bar:** bg-primary text-white h-16 with logo, user profile, logout button
- **Breadcrumbs:** text-sm with chevron separators for context
- **Back Buttons:** Outlined style with left arrow icon

### Dashboard Cards
- **Structure:** Elevated surface (shadow-md), rounded corners (rounded-lg), p-6
- **Content:** Icon at top (text-primary), h3 title, description text-secondary, primary button
- **Hover:** Subtle lift effect (hover:shadow-lg transition)

### Forms
- **Fieldsets:** border border-gray-300 dark:border-gray-600, rounded-lg, p-6, mb-6
- **Legend:** bg-surface px-2, positioned on border
- **Inputs:** border border-gray-300, rounded-md, px-4 py-2, focus:ring-2 focus:ring-primary focus:border-primary
- **Required Fields:** Asterisk in label, red color
- **Validation:** Error text below input in error color, input border turns red
- **Submit Buttons:** bg-primary text-white px-8 py-3 rounded-md, positioned bottom-right

### Tables
- **Structure:** Full-width, bordered, rounded corners
- **Header:** bg-gray-100 dark:bg-surface font-semibold sticky top-0
- **Rows:** Alternating bg-white/bg-gray-50 in light mode, hover:bg-gray-100
- **Cell Padding:** px-4 py-3
- **Actions Column:** Icon buttons (view, edit, delete) with tooltips
- **Empty State:** Centered message with illustration suggestion

### Buttons
- **Primary:** bg-primary text-white hover:bg-primary-variant
- **Secondary:** bg-secondary text-white
- **Outlined:** border-2 border-primary text-primary hover:bg-primary hover:text-white
- **Icon Buttons:** Square, p-2, rounded-md, text-gray-600 hover:text-primary hover:bg-gray-100
- **Sizes:** Small (px-4 py-2 text-sm), Medium (px-6 py-2), Large (px-8 py-3)

### Status Badges
- **Pill-shaped:** rounded-full px-3 py-1 text-xs font-medium
- **Paid:** bg-green-100 text-green-800
- **Pending:** bg-orange-100 text-orange-800
- **Overdue:** bg-red-100 text-red-800

### Search & Filters
- **Search Bar:** Left-aligned, icon inside input, w-full md:w-96
- **Filter Dropdowns:** Minimal style, align right on desktop
- **Clear Filters:** Small text link next to filters

---

## Page-Specific Layouts

### Login Page
- Centered card (max-w-md) with system title/logo
- Clean form with stacked inputs
- Role selector as dropdown
- Blue primary button full-width
- Subtle background gradient (optional)

### Dashboard
- Welcome header with user name
- 2-column grid of feature cards (Student Management, Staff Management)
- Each card: icon, title, description, action button
- Quick stats bar at top (total students, total staff, pending fees)

### Student/Staff Management
- Search bar prominent at top
- Action buttons (Add New) aligned right
- Data table with: Name, ID, Contact, Status, Actions
- Pagination at bottom if needed
- Form opens in same page or modal overlay

### Forms (Add/Edit)
- Multi-fieldset layout for organized sections
- 2-column responsive grid within fieldsets
- Clear section headers: Personal Information, Parent Details, Fee Details
- Fee calculation auto-updates (balance = total - paid - scholarship)
- Save/Cancel buttons bottom-right

---

## Images

**No large hero images needed** - This is a utility application focused on functionality.

**Icon Usage:**
- Dashboard cards: Use Heroicons for Students (academic-cap), Staff (user-group)
- Form sections: Small icons in fieldset legends for visual anchors
- Table actions: Eye (view), pencil (edit), trash (delete)
- Status indicators: Check-circle, exclamation, x-circle

---

## Animation Guidelines

**Minimal, purposeful animations only:**
- Button hover: Subtle scale (scale-105) or background color transition
- Card hover: Shadow elevation change (transition-shadow)
- Form validation: Shake animation on error
- Loading states: Simple spinner for data fetch
- **No page transitions, parallax, or decorative animations**