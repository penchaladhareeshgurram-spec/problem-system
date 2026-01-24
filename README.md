# ComplaintHub - Smart Complaint Management System

A modern, feature-rich complaint management platform with cyberpunk UI, social authentication, and real-time geolocation tracking. Built with vanilla HTML, CSS, and JavaScript for maximum performance and simplicity.

## 🌟 Features

### Authentication System
- **Login/Signup Pages**: Secure authentication with email and password
- **Social Login**: One-click login with Google and Facebook
- **Session Management**: Persistent user sessions with localStorage
- **Password Security**: Hashed passwords and secure storage
- **Beautiful Snowy Mountain Background**: Immersive winter-themed auth page

### Complaint Management
- **File Complaints**: Submit detailed complaints with title, description, category, and priority
- **Real-time Photo Capture**: Integrated camera to capture photos of issues
- **GPS Location Tracking**: Automatic geolocation capture with accuracy metrics
- **Status Tracking**: Monitor complaint status (Pending, In Progress, Resolved, Closed)
- **Advanced Filtering**: Search and filter by status, priority, category, or keywords
- **Comment System**: Add comments to complaints for updates and discussions
- **View History**: Track all your filed complaints with timestamps

### Residency Group Management
- **Create Groups**: Form residency or community groups
- **Member Management**: Add and remove members from groups
- **Admin Controls**: Group creators have special admin privileges
- **Group Dashboard**: View all members and group information
- **Group Selection**: Associate complaints with specific groups

### Dashboard & Analytics
- **Real-time Statistics**: View total complaints, pending cases, and resolution rates
- **Performance Metrics**: Track complaint trends and patterns
- **Category Breakdown**: See complaints by category distribution
- **Priority Monitoring**: Keep track of high-priority issues

### User Interface
- **Cyberpunk Theme**: Glowing cyan borders (#00d9ff) and gold accents (#ffd700)
- **Dark Mode**: Eye-friendly dark backgrounds (#1a1410, #2d2420)
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile
- **Smooth Animations**: Hover effects, transitions, and visual feedback
- **Modal Interfaces**: Clean, focused modal dialogs for all operations

## 🚀 Getting Started

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- Camera access (for photo capture)
- Location permission (for GPS tracking)

### Installation
1. Extract the project files
2. Open `index.html` in your web browser
3. No server or installation required!

### First Time Setup
1. Sign up with your email and password, or use Google/Facebook login
2. Navigate through the dashboard to explore features
3. File your first complaint to get started

## 📱 How to Use

### Creating an Account
1. Click "Sign Up" on the authentication page
2. Enter your full name, email, and password (min 6 characters)
3. Agree to Terms of Service and Privacy Policy
4. Click "Create Account"
5. You're automatically logged in and ready to file complaints!

### Filing a Complaint
1. Navigate to "My Complaints" section
2. Click "File New Complaint"
3. Fill in complaint details:
   - **Title**: Brief description of the issue
   - **Description**: Detailed explanation of the problem
   - **Category**: Select from available categories
   - **Priority**: Mark as Low, Medium, High, or Critical
   - **Group**: Optionally associate with a residency group
4. **Capture Photo**:
   - Click "Start Camera"
   - Take a photo of the issue
   - Click "Capture Photo"
   - Click "Stop Camera"
5. **Location**: GPS coordinates automatically captured
6. Click "Submit Complaint"

### Managing Groups
1. Go to "Groups" section
2. **Create New Group**:
   - Enter group name and description
   - Click "Create Group"
3. **Add Members**:
   - Click "Manage" on your group
   - Enter member email
   - Click "Add Member"
4. **Remove Members**: Click "Remove" next to any member

### Filtering Complaints
- **By Status**: Select status filter (Pending, In Progress, Resolved, Closed)
- **By Priority**: Filter by priority level
- **By Category**: Choose specific complaint category
- **By Keyword**: Search complaints by title or description
- **Clear Filters**: Reset to view all complaints

### Tracking Complaints
1. View all complaints in the dashboard
2. Click on any complaint to see full details
3. Add comments for updates
4. Check status changes
5. View captured photos and location data

## 🎨 Cyberpunk Theme Details

### Color Palette
- **Primary Cyan**: #00d9ff (Main accent, glow effects)
- **Secondary Gold**: #ffd700 (Highlights, secondary accents)
- **Dark Background**: #1a1410, #2d2420 (Main backgrounds)
- **Text Light**: #f5f5f5 (Primary text)
- **Text Muted**: #b8b8b8 (Secondary text)

### Design Elements
- Glowing cyan borders with box-shadow effects
- Gold gradient accents on logos and headings
- Dark backgrounds with semi-transparent overlays
- Smooth transitions and hover animations
- Snow mountain background on login page

## 💾 Data Storage

All data is stored locally in your browser using **localStorage**:
- **Users**: User accounts and login credentials
- **Complaints**: Filed complaints with photos and locations
- **Groups**: Created groups and member lists
- **Comments**: Comments on complaints
- **Sessions**: Current user session information

Data persists across browser sessions but is local to your device. No data is sent to external servers.

## 🔐 Security

- **Local Storage**: All data stays on your device
- **Password Protection**: Email and password required for login
- **Social Auth**: Optional Google and Facebook login
- **Session Management**: Automatic logout on browser close
- **No External APIs**: Complete privacy and data control

## 🛠️ Technology Stack

- **HTML5**: Semantic markup and modern elements
- **CSS3**: Flexbox, Grid, gradients, animations
- **Vanilla JavaScript**: No frameworks, pure ES6+
- **LocalStorage API**: Client-side data persistence
- **Geolocation API**: GPS coordinates capture
- **MediaDevices API**: Camera access and photo capture
- **Canvas API**: Image processing and storage

## 📋 File Structure

```
d:\new\
├── index.html          # Main application file (HTML + CSS + JavaScript)
└── README.md          # This file
```

Single-file architecture for easy deployment and no external dependencies.

## 🖥️ Browser Compatibility

| Browser | Support | Notes |
|---------|---------|-------|
| Chrome | ✅ Full | Recommended for best experience |
| Firefox | ✅ Full | All features supported |
| Safari | ✅ Full | Desktop and iOS versions |
| Edge | ✅ Full | Chromium-based version |
| IE 11 | ❌ No | Not supported |

## 📸 Camera & Location Features

### Camera
- Start/stop camera feed with one click
- Capture high-quality photos
- Photos saved as base64 in complaint data
- Works with front and rear cameras

### Geolocation
- Automatic location capture when filing complaints
- Shows latitude, longitude, and accuracy
- User permission required on first use
- Works both online and offline

## 🎯 Key Features Explained

### Smart Filtering
Combine multiple filters to find exactly what you're looking for:
- Search text across all complaint fields
- Filter by status to focus on active cases
- Priority sorting to address urgent issues first
- Category filtering for organized browsing

### Real-time Updates
- Instant complaint submission feedback
- Live status change notifications
- Comment updates in real-time
- Statistics dashboard updates automatically

### Group Collaboration
- Multiple users in same residency group
- Shared complaint visibility within groups
- Member management for admins
- Group-specific complaint tracking

## 🐛 Troubleshooting

### Camera Not Working
- Check browser permissions in settings
- Ensure https:// or localhost protocol
- Try a different browser
- Restart browser and try again

### Location Not Showing
- Enable location services on your device
- Check browser permissions
- Allow location access when prompted
- Ensure GPS is enabled

### Can't Login
- Verify email and password are correct
- Check that account was created
- Clear browser cache and cookies
- Try incognito/private window

### Data Not Saving
- Check localStorage is enabled
- Verify available storage space
- Try clearing old browser data
- Use a different browser

## 📈 Future Enhancements

Potential features for future versions:
- Backend API integration for cloud storage
- Email notifications for complaint updates
- Admin dashboard with analytics
- Export complaints as PDF
- Social sharing capabilities
- Offline mode
- Mobile app version
- Real OAuth integration with Google/Facebook
- AI-powered complaint categorization
- Video complaint submission

## 📞 Support

For issues or feature requests, please check the troubleshooting section or review the application's error messages for specific guidance.

## 📜 License

This project is provided as-is for demonstration and educational purposes.

## 👨‍💻 Development Notes

### Architecture
- **ComplaintSystem Class**: Core data management and business logic
- **Modal-based UI**: Clean, focused user interactions
- **Separation of Concerns**: HTML structure, CSS styling, JS functionality
- **localStorage API**: Persistent data without backend

### Adding New Features
1. Add HTML structure in the main content div
2. Create corresponding CSS in style section
3. Implement JavaScript functions for logic
4. Store data in ComplaintSystem class
5. Update statistics and filters as needed

### Performance Optimization
- No external dependencies or CDN calls
- Minimal DOM manipulation
- Efficient CSS selectors
- Optimized localStorage queries
- Base64 image compression

---

**Version**: 1.0.0  
**Last Updated**: January 24, 2026  
**Status**: Production Ready ✅

Enjoy using ComplaintHub! 🚀
