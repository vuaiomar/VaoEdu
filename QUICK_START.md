# VaoEdu Quick Start Guide

## Getting Started

### 1. Installation & Setup

```bash
# Install dependencies
npm install
# or
pnpm install

# Run development server
npm run dev
# or
pnpm dev

# Open browser
# Visit http://localhost:3000
```

### 2. First Time Setup

1. **Login with Pi Network**
   - Click login button
   - Authenticate via Pi Network SDK
   - System initializes with seed data

2. **Select Your Role**
   - Super Admin: Full system access
   - School Admin: School configuration
   - Teacher: Class management
   - Parent: View child's information

3. **Explore Dashboard**
   - View home statistics
   - Navigate between modules
   - Access help documentation

## VaoEdu Main Features

### Students Module
- Add new students
- View student records
- Track academic progress
- Generate ID cards
- Manage promotions

### Academics
- Create classes with multiple streams
- Manage subjects
- Configure grading scales
- Generate report cards
- Track performance

### Attendance
- Daily attendance marking
- Absence alerts
- Monthly reports
- Parent notifications

### Parent Portal
- View child's results
- Check attendance
- Access announcements
- View report cards

## SmartTimetable Module

### Quick Setup (5 minutes)

**Step 1: Configure Periods**
1. Navigate to: **SmartTimetable → Configure**
2. Click **"Periods & Breaks"** tab
3. Add periods (already has defaults)
4. Add lunch/break periods
5. Save changes

**Step 2: Setup Streams**
1. Click **"Streams"** tab
2. Add class streams (Form 1A, Form 1B, etc.)
3. Set capacity per stream
4. Save configuration

**Step 3: Define Rules**
1. Click **"Scheduling Rules"** tab
2. Add constraints (prevent double-booking, etc.)
3. Enable/disable as needed
4. Save rules

**Step 4: Generate Timetable**
1. Navigate to: **SmartTimetable → Generate**
2. Review the statistics
3. Click **"Generate Timetables"** button
4. Wait 5-15 seconds for completion
5. Review results and conflicts

**Step 5: View & Export**
1. Navigate to: **SmartTimetable → View**
2. Switch between Master/Teacher/Class views
3. Print if needed
4. Navigate to **SmartTimetable → Export**
5. Choose format and download

## Navigation Guide

### Bottom Navigation (Mobile/Tablet)
- **Home**: Dashboard and overview
- **Students**: Student management
- **Exams**: Exam configuration
- **Attendance**: Daily tracking
- **Classes**: Class setup

### Admin Menu (Top Right)
- **Settings**: System configuration
- **Theme**: Light/Dark mode
- **Logout**: Sign out

### SmartTimetable Menu
- **Configure**: Setup periods and rules
- **Generate**: AI-powered creation
- **View**: Display timetables
- **Edit**: Drag-drop adjustments
- **Export**: Download in multiple formats

## Common Tasks

### Add a New Student
1. Go to **Students**
2. Click **"+ Add Student"**
3. Enter name, admission number, class
4. Select stream/section
5. Click **"Save"**

### Enter Student Grades
1. Go to **Exams**
2. Select exam and class
3. Click **"Enter Marks"**
4. Fill in grades for each subject
5. Auto-calculated grade appears
6. Click **"Save"**

### Mark Attendance
1. Go to **Attendance**
2. Select date and class
3. Check present/absent boxes
4. Click **"Save Attendance"**

### Generate Report Card
1. Go to **Academics**
2. Select student
3. Choose term/exam
4. Click **"Generate Report Card"**
5. Print or download

### Create Timetable
1. Complete all configuration steps (see SmartTimetable Quick Setup)
2. Go to **SmartTimetable → Generate**
3. Click **"Generate Timetables"**
4. Review results
5. Save and export

## Export Options

### Students
- **CSV**: Spreadsheet format
- **Excel**: Full workbook
- **PDF**: Print-ready

### Timetables
- **CSV**: Editable spreadsheet
- **Excel**: Formatted workbook
- **HTML**: Web view
- **JSON**: Technical format

### Reports
- **PDF**: Print-ready format
- **Excel**: Data analysis
- **HTML**: Email-friendly

## Tips & Tricks

### Performance
- Use mobile view for portability
- Print to PDF for sharing
- Export overnight for large data
- Clear cache if slow

### Data Management
- Regularly export data
- Backup important records
- Test timetable generation
- Review conflicts monthly

### Navigation
- Use back buttons to navigate
- Scroll horizontally on small screens
- Use search to find students
- Filter tables by column

### Timetable Tips
- Configure all periods before generating
- Keep rules simple initially
- Test generation with few streams first
- Review conflicts before publishing
- Export multiple formats for different uses

## Troubleshooting

### "No data displayed"
- Check internet connection
- Verify Pi Network authentication
- Clear browser cache
- Reload page

### Timetable generation slow
- Close other applications
- Reduce number of streams temporarily
- Simplify scheduling rules
- Try again later

### Export not working
- Check browser storage permissions
- Verify internet connection
- Try different export format
- Check file size

### Mobile display issues
- Rotate to landscape for wide tables
- Use zoom controls if needed
- Clear browser cache
- Try different browser

## User Roles & Permissions

| Feature | Super Admin | School Admin | Teacher | Parent |
|---------|------------|-------------|---------|--------|
| Student Records | ✓ | ✓ | ✓ | ✓* |
| Attendance | ✓ | ✓ | ✓ | ✗ |
| Grades | ✓ | ✓ | ✓ | ✓* |
| Timetable | ✓ | ✓ | ✗ | ✓* |
| Exams | ✓ | ✓ | ✗ | ✗ |
| Admin Settings | ✓ | ✓ | ✗ | ✗ |

*Parent can only view their own child's information

## Keyboard Shortcuts

- **Tab**: Navigate between fields
- **Enter**: Submit form / Select item
- **Escape**: Close dialog
- **Ctrl+S**: Save (context-dependent)
- **Ctrl+P**: Print current view

## Device Compatibility

### Desktop
- Chrome/Chromium: ✓ Full support
- Firefox: ✓ Full support
- Safari: ✓ Full support
- Edge: ✓ Full support

### Mobile
- iOS Safari: ✓ Responsive
- Android Chrome: ✓ Responsive
- Mobile Firefox: ✓ Responsive

### Tablets
- iPad: ✓ Full support
- Android Tablets: ✓ Full support

## Data Privacy

- All data stored locally (not sent to external servers)
- Pi Network authentication only
- No third-party tracking
- GDPR compliant (no cookies)
- Exportable for backup

## Getting Help

1. **In-App Help**: Hover over ? icons
2. **Documentation**: See SMARTTIMETABLE.md
3. **Common Issues**: Check Troubleshooting section
4. **Advanced Topics**: See IMPLEMENTATION_SUMMARY.md

## Next Steps

1. ✅ Complete first-time setup
2. ✅ Add 5-10 test students
3. ✅ Create exam and enter grades
4. ✅ Generate a test timetable
5. ✅ Explore export options
6. ✅ Test on mobile device
7. ✅ Invite other admin users
8. ✅ Configure parent portal
9. ✅ Schedule recurring tasks
10. ✅ Backup data regularly

## Support

- **Documentation**: `/lib/vaoedu/SMARTTIMETABLE.md`
- **Code Examples**: Check component files
- **Live Help**: Contact support team
- **Feedback**: Submit feature requests

---

**Welcome to VaoEdu!** 🎓

Start managing your school like never before.
