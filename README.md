# Webinar Metrics Dashboard

A fully responsive professional metrics dashboard built with **Vite + React + TypeScript + Tailwind CSS**. This dashboard displays webinar performance metrics in a modern, clean data table with no authentication required - static data only.

## 🚀 Features

- **Fully Responsive Design**: Mobile-first approach with collapsible sidebar and adaptive layouts
- **Modern UI Components**: Clean SaaS-style dashboard with glassmorphism effects
- **Interactive Data Table**: Search, sort, and filter metrics with color-coded conversion badges
- **Summary Statistics**: Top-level KPI cards with icons and animations
- **Mobile Optimization**: Stacked card view for mobile devices, horizontal scrolling for tablets
- **Dark Mode Toggle**: Light/dark theme switching (UI ready)
- **Professional Typography**: Inter font with proper scaling and spacing

## 📊 Dashboard Layout

### Desktop (lg+)
- **Sidebar**: Full navigation with menu items (Dashboard, Reports, Settings)
- **Header**: Title, subtitle, and dark mode toggle
- **Main Content**: Summary cards + full data table with sorting

### Tablet (md)
- **Compact Sidebar**: Icons with labels
- **Horizontal Scrolling**: Table scrolls horizontally when needed
- **Responsive Cards**: Summary stats adapt to screen size

### Mobile (sm)
- **Collapsible Sidebar**: Overlay with hamburger menu
- **Stacked Cards**: Table converts to card-based layout
- **Touch-Friendly**: Large tap targets and proper spacing

## 🛠️ Tech Stack

- **Frontend Framework**: React 18 with TypeScript
- **Build Tool**: Vite 4
- **Styling**: Tailwind CSS 3
- **Icons**: Lucide React
- **Responsive Design**: Mobile-first with Tailwind breakpoints

## 📋 Data Structure

The dashboard displays 17 key webinar metrics including:

- **Registrants & Show-ups**: Total registrations and attendance rates
- **Engagement Metrics**: Live pitch attendance and stay rates  
- **Conversion Funnel**: Purchase rates and onboarding metrics
- **Upgrade Pipeline**: Elite upgrade calls and close rates

### Color-Coded Conversion Badges
- 🟢 **Green**: Valid percentage values (e.g., "46.41%")
- 🔴 **Red**: Division errors ("#DIV/0!")
- ⚪ **Gray**: Empty or missing values

## 🚀 Quick Start

### Prerequisites
- Node.js 16+ and npm/yarn
- Modern web browser

### Installation

1. **Clone or download** this project
2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Start development server**:
   ```bash
   npm run dev
   ```

4. **Open browser** to `http://localhost:5173`

### Build for Production

```bash
npm run build
npm run preview
```

## 📱 Responsive Breakpoints

- **Mobile**: `< 640px` - Stacked card layout, collapsible sidebar
- **Tablet**: `640px - 1024px` - Horizontal scroll table, compact sidebar  
- **Desktop**: `> 1024px` - Full layout with fixed sidebar

## 🎨 Design System

### Colors
- **Background**: `bg-slate-100` (light gray)
- **Cards**: `bg-white` with `shadow-lg`
- **Primary**: Blue (`blue-600`, `blue-100`)
- **Success**: Green (`green-600`, `green-100`) 
- **Error**: Red (`red-600`, `red-100`)
- **Text**: Gray scale (`gray-900`, `gray-700`, `gray-500`)

### Typography
- **Headings**: `font-semibold` with responsive sizing
- **Body**: `text-sm` and `text-base` with proper line heights
- **Labels**: `text-xs` uppercase with tracking

### Spacing & Layout
- **Cards**: `rounded-xl` with `p-6` padding
- **Grid**: CSS Grid with responsive columns
- **Gaps**: Consistent `space-y-4` and `gap-4`

## 📁 Project Structure

```
src/
├── components/
│   ├── Sidebar.tsx          # Navigation sidebar
│   ├── Header.tsx           # Top header with title
│   └── MetricsTable.tsx     # Main data table component
├── data/
│   └── metricsData.ts       # Static metrics data
├── App.tsx                  # Main app component
├── main.tsx                 # React entry point
└── index.css                # Tailwind imports & custom styles
```

## 🔧 Customization

### Adding New Metrics
1. Update `src/data/metricsData.ts` with new data
2. Modify the `MetricData` interface if needed
3. Table will automatically render new columns

### Styling Changes
- Edit `tailwind.config.js` for theme customization
- Modify `src/index.css` for custom CSS classes
- Update component classes for design changes

### Adding Features
- **Authentication**: Add login components and routing
- **Backend Integration**: Replace static data with API calls
- **Charts**: Add Chart.js or Recharts for visualizations
- **Export**: Add CSV/PDF export functionality

## 🌟 Key Features Implemented

✅ **Fully Responsive Layout**  
✅ **Search & Sort Functionality**  
✅ **Color-Coded Conversion Badges**  
✅ **Summary Statistics Cards**  
✅ **Mobile Card View**  
✅ **Fade-in Animations**  
✅ **Professional Typography**  
✅ **Hover Effects & Transitions**  
✅ **Accessible Design**  

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

**Built with ❤️ using Vite + React + Tailwind CSS**
