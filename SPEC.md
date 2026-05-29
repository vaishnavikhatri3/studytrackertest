# Study Tracker - Specification

## Concept & Vision

A focused, minimalist study tracker that helps students track their learning time with a calm, distraction-free interface. The app feels like a personal study companion — encouraging without being pushy, organized without being overwhelming. It embraces a warm, paper-like aesthetic reminiscent of a well-loved notebook.

## Design Language

### Aesthetic Direction
Warm minimalism inspired by Japanese stationery design — clean lines, generous whitespace, soft shadows, and tactile depth. The interface should feel like a premium digital notebook.

### Color Palette
- **Background**: #FAF8F5 (warm off-white, paper-like)
- **Surface**: #FFFFFF (cards and elevated elements)
- **Primary**: #5C6BC0 (soft indigo — calm, focused)
- **Secondary**: #78909C (blue-grey — supporting text)
- **Accent**: #EF5350 (warm coral — for active states and alerts)
- **Success**: #66BB6A (soft green — completed sessions)
- **Text Primary**: #37474F (dark blue-grey)
- **Text Secondary**: #78909C (medium blue-grey)

### Typography
- **Headings**: "DM Serif Display" — elegant, readable serif
- **Body**: "Inter" — clean, modern sans-serif
- **Monospace** (timer): "JetBrains Mono" — technical precision

### Spatial System
- Base unit: 8px
- Content max-width: 800px
- Card padding: 24px
- Section gaps: 32px
- Border radius: 12px (cards), 8px (buttons), 24px (pills)

### Motion Philosophy
- Subtle, purposeful animations
- Timer counting: smooth CSS transition
- Card hover: gentle lift with soft shadow expansion (150ms ease-out)
- Button press: slight scale down (0.98)
- Session start/stop: satisfying pulse animation

### Visual Assets
- Icons: Phosphor Icons (regular weight) — friendly, consistent
- Decorative: Subtle dot grid pattern on background
- No images needed — pure interface design

## Layout & Structure

### Page Structure
1. **Header** — App title "Study Tracker" with subtle tagline
2. **Timer Section** — The hero element, large and prominent
3. **Subject Selector** — Quick dropdown to select what you're studying
4. **Session Controls** — Start, Pause, Stop buttons
5. **Today's Stats** — Cards showing today's total, current streak, sessions completed
6. **Recent Sessions** — List of recent study sessions with duration and subject

### Responsive Strategy
- Single column layout that works on all devices
- Timer remains prominent at all sizes
- Cards stack vertically on mobile
- Touch-friendly button sizes (min 48px)

## Features & Interactions

### Core Features

1. **Study Timer**
   - Large digital display showing HH:MM:SS
   - Starts at 00:00:00, counts up when active
   - Pulses gently while running
   - Persists across page refresh (continues counting)

2. **Subject Selection**
   - Dropdown with preset subjects: Math, Science, Language, History, Programming, Other
   - Shows currently selected subject as a pill
   - Can add custom subjects

3. **Session Management**
   - Start: Begins timer, changes state to "studying"
   - Pause: Pauses timer, preserves time
   - Stop: Ends session, saves to history, resets timer
   - Resume: Continues from paused state

4. **Statistics Dashboard**
   - Today's total study time
   - Number of sessions today
   - Current streak (consecutive days with study)
   - Average session length

5. **Session History**
   - Last 10 sessions displayed
   - Shows: Subject, Duration, Date/Time
   - Delete individual sessions

### Interaction Details

- **Start Button**: Transforms to Pause when active, green accent
- **Stop Button**: Only visible when timer has started, coral accent
- **Hover States**: Cards lift slightly, buttons brighten
- **Empty State**: Friendly message when no sessions recorded yet

### Data Persistence
- All data stored in localStorage
- Sessions saved as JSON array
- Settings (custom subjects) also in localStorage

## Component Inventory

### Timer Display
- States: idle (grey), running (primary with pulse), paused (secondary)
- Large monospace font, centered
- Subtle glow effect when running

### Control Buttons
- States: default, hover, active, disabled
- Primary action (Start): Primary color, prominent
- Secondary actions (Pause, Stop): Outlined style
- 48px minimum height for touch

### Subject Pill
- Shows selected subject with dot indicator
- Click to change
- Subtle background color coding per subject

### Stats Card
- Icon, value, label layout
- Soft shadow, rounded corners
- Hover: slight lift

### Session Item
- Subject name, duration, timestamp
- Swipe to delete (or delete button)
- Hover highlight

## Technical Approach

- **Stack**: Single HTML file with embedded CSS and JavaScript
- **No build step**: Runs directly in browser
- **Dependencies**: Google Fonts (DM Serif Display, Inter, JetBrains Mono), Phosphor Icons CDN
- **Data Model**:
  ```json
  {
    "sessions": [
      { "id": "uuid", "subject": "Math", "duration": 3600, "date": "ISO timestamp" }
    ],
    "subjects": ["Math", "Science", "Language", "History", "Programming", "Other"],
    "settings": { "customSubjects": [] }
  }
  ```
- **Timer Logic**: setInterval at 1 second, handles pause/resume, persists elapsed time