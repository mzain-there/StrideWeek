# StrideWeek 🏃‍♂️

**StrideWeek** is a modern, mobile-responsive weekly habit tracker web application. Track your daily habits throughout the week, visualize your progress with statistics, and save snapshots of your journey.

---

## 🎯 Features

### Tracker Page
- **Weekly Habit Grid**: Add unlimited tasks/habits and track completion for each day of the week
- **Desktop & Mobile Views**: Responsive table layout (desktop) and card-based interface (mobile)
- **Color-Coded Tasks**: Each task gets a unique color for visual identification
- **Real-Time Progress**: Live updates as you check off completed tasks

### Statistics & Analytics
- **Daily Average Stats**: View completion percentage for each day of the week with color-coded bars
  - 🟢 Green (≥80%): Excellent
  - 🟡 Orange (≥50%): Good
  - 🔴 Red (<50%): Keep going
- **Weekly Average Stats**: 
  - Overall completion percentage with animated ring chart
  - Best performing day
  - Top habit
  - Total checks completed

### Save & History System
- **Daily Saves**: Snapshot of today's task completion percentage and individual task status
- **Weekly Saves**: Summary of the entire week with daily breakdown and detailed task table
- **Auto-Sync**: Automatically updates existing saves when you change checkboxes
- **History Tab**: Browse all saved daily and weekly snapshots
- **Delete History**: Remove individual saves from your history

### Persistent Storage
- **LocalStorage Integration**: All data persists in your browser
- **Auto-Load**: Tasks and checkboxes restore automatically on page refresh
- **Weekly State Tracking**: Current week's progress is always preserved

---

## 🚀 Getting Started

### Installation
1. Save `StrideWeek.html` to your desired location
2. Open the file in any modern web browser:
   - Chrome, Firefox, Safari, Edge (all supported)
   - Mobile browsers: iOS Safari, Chrome Mobile, Firefox Mobile

### First Time Use
1. **View Default Tasks**: The app starts with 5 suggested habits:
   - Wake up at 5 AM
   - Morning exercise
   - Read for 30 mins
   - Drink 8 glasses of water
   - Daily planning & review

2. **Customize Your Tasks**:
   - Click on any task name to edit it
   - Use the **+ Add new habit or task** button to create new ones
   - Click the ✕ button to delete tasks

3. **Track Your Progress**:
   - Check the boxes for each day as you complete tasks
   - The current day is highlighted in the header
   - View live statistics to monitor your performance

4. **Save Your Progress**:
   - **💾 Save Daily**: Snapshot today's completion data
   - **🗓 Save Weekly**: Save a full week summary with task details
   - View historical saves in the **History** tab

---

## 📊 How It Works

### Main Interface
- **Header**: Shows current week range (Mon – Sun) and last save timestamp
- **Navigation**: Switch between **Tracker** and **History** pages using the nav buttons
- **Task Table/Cards**: Displays all your habits with checkboxes for each day
- **Action Bar**: Buttons for saving, viewing statistics, and clearing the week

### Statistics Modes

#### Daily Average (📊)
Shows a bar chart with completion percentage for each day of the week. Colors indicate performance:
- The current day is highlighted
- Weekly average is shown at the bottom
- Displays best-performing day

#### Weekly Average (📈)
Displays a circular progress ring and key metrics:
- Overall week completion %
- Performance rating (Excellent 🔥 / Good 👍 / Keep going 💪)
- Total checks completed vs. possible
- Best day of the week
- Top-performing habit

### Saving Your Data

**Daily Save**:
- Captures today's task completion percentage
- Stores individual task status (Done ✓ / Missed ✗)
- Can be updated multiple times in a day (only latest is kept)

**Weekly Save**:
- Full-week snapshot with daily percentages
- Expandable task detail table showing which days you completed each habit
- Week boundaries are Monday – Sunday
- Replaces previous save for the same week

**Auto-Sync Feature**:
- When you modify checkboxes, existing saves automatically update
- Shows subtle sync notification without interrupting your workflow

---

## 💾 Data Storage

All data is stored **locally in your browser** using the Web Storage API:

- **`sw_week_state`**: Current week's tasks and checkboxes
- **`sw_daily_saves`**: Array of daily snapshots
- **`sw_weekly_saves`**: Array of weekly snapshots

### Important Notes
- Data is **NOT synced** across devices or browsers
- Clearing browser cache/storage will erase all data
- Each browser stores separate data
- No server connection required (completely offline-capable)

---

## 📱 Mobile Optimization

StrideWeek is fully responsive:
- **Mobile (<600px)**: Card-based layout with stacked task views
- **Desktop (≥600px)**: Traditional table layout
- **Touch-Friendly**: Large checkboxes and buttons optimized for mobile interaction
- **Safe Area Support**: Adapts to notches on modern mobile devices (iPhone X+)
- **Web App Mode**: Install as PWA on iOS/Android for app-like experience

---

## 🎨 Design Features

### Visual Polish
- Warm, earthy color palette (browns, golds, greens)
- Smooth animations and transitions
- Splash screen with loading progress on startup
- Toast notifications for user actions
- Decorative gradient backgrounds

### Accessibility
- Semantic HTML structure
- Keyboard-navigable interface
- Clear visual feedback on interactive elements
- Readable typography with proper contrast

---

## 📝 Default Tasks

When you first open StrideWeek, it includes these starter habits:
1. Wake up at 5 AM
2. Morning exercise
3. Read for 30 mins
4. Drink 8 glasses of water
5. Daily planning & review

Feel free to customize or replace these with your own goals!

---

## 🔧 Keyboard Shortcuts & Tips

- **Tab**: Navigate between tasks and buttons
- **Enter**: Check/uncheck focused checkbox
- **Click task name**: Edit the task
- **+ button**: Add a new task
- **✕ button**: Delete a task
- **History tab**: Review past performance and identify patterns

---

## 🐛 Troubleshooting

### Tasks are not saving
- Check if your browser allows localStorage (check privacy settings)
- Try a different browser if the issue persists
- Ensure you're using the latest browser version

### Data disappeared
- Clearing browser cache or using "Clear browsing data" will erase stored data
- Use private/incognito mode if you want temporary tracking (data clears on close)

### Mobile interface not appearing
- Refresh the page
- Check if your device width is less than 600px
- Some browsers may cache old layouts; try force refresh (Ctrl+Shift+R or Cmd+Shift+R)

---

## 🌟 Tips for Success

1. **Be Consistent**: Track daily for best results
2. **Start Small**: Begin with 3-5 achievable habits
3. **Save Regularly**: Use "Save Daily" before important tasks
4. **Review History**: Check the History tab weekly to spot trends
5. **Adjust as Needed**: Edit tasks based on what works for you
6. **Mobile-First**: Use on your phone for easy daily access

---

## 📄 Technical Details

- **Language**: HTML5, CSS3, JavaScript (Vanilla)
- **Storage**: Browser LocalStorage API
- **Compatibility**: All modern browsers (Chrome 60+, Firefox 55+, Safari 12+, Edge 79+)
- **File Size**: Single ~80KB HTML file
- **Dependencies**: None (fully self-contained)
- **Offline**: Fully functional without internet connection

---

## 📜 License & Usage

This project is free to use and modify for personal use. Enjoy building better habits with **StrideWeek**! 🎯

---

## 🤝 Contributing

Have suggestions or found a bug? Feel free to modify the code to suit your needs. The app is entirely self-contained in one HTML file for easy customization.

---

## 📞 Support

For the best experience:
- Use the latest version of your preferred browser
- Enable JavaScript (required for functionality)
- Allow browser storage permissions
- Keep your browser updated

---

**Start tracking, stay consistent, and watch your progress soar!** 🚀

Happy habit building with **StrideWeek**! 💪
