# 🏦 Thriftify - Admin Dashboard with Phone Field Implementation

A modern React TypeScript application for managing users, transactions, and notes with an integrated phone number field featuring real-time formatting and validation.

## ✨ Features

### 🔐 Authentication
- Email/Password login
- Admin and user roles
- Secure Firebase authentication
- Password reset functionality
- Auto logout warning

### 👥 User Management
- Create new users with phone numbers
- Edit user details
- View comprehensive user profiles
- User search functionality
- Account status management

### 💰 Transaction Management
- Record credit/debit transactions
- View transaction history
- Financial summary dashboard
- Balance tracking

### 📞 Phone Number Field (NEW)
- ✅ Real-time formatting: `(123) 456-7890`
- ✅ International support: `+44 (123) 456-7890`
- ✅ Smart validation: 10+ digits required
- ✅ Raw digit storage in database
- ✅ Centralized phone utilities
- ✅ Optional field support

### 📝 Admin Notes
- Add notes to user profiles
- Track administrative actions
- Search and filter notes

## 🛠️ Tech Stack

| Technology | Version | Purpose |
|-----------|---------|---------|
| React | 18.3.1 | UI Framework |
| TypeScript | 5.5.3 | Type Safety |
| Vite | 5.4.8 | Build Tool |
| Tailwind CSS | 3.4.1 | Styling |
| Firebase | 10.14.1 | Backend/Database |
| Lucide React | 0.344.0 | Icons |
| bcryptjs | 2.4.3 | Password Hashing |

## 📂 Project Structure

```
thriftify/
├── src/
│   ├── components/
│   │   ├── admin/
│   │   │   ├── AddUserModal.tsx          (Create user with phone)
│   │   │   ├── EditUserModal.tsx         (Edit user phone)
│   │   │   ├── UserDetailsModal.tsx      (Display phone)
│   │   │   ├── AdminDashboard.tsx
│   │   │   ├── UserManagement.tsx
│   │   │   └── TransactionManagement.tsx
│   │   ├── user/
│   │   │   ├── UserDashboard.tsx
│   │   │   └── TransactionList.tsx
│   │   ├── Header.tsx
│   │   ├── LoginForm.tsx
│   │   └── AutoLogoutWarning.tsx
│   ├── utils/
│   │   └── phoneUtils.ts               (Phone formatting & validation)
│   ├── services/
│   │   └── firebase.ts                 (Database integration)
│   ├── contexts/
│   │   ├── AppContext.tsx              (App state management)
│   │   └── AuthContext.tsx             (Auth state management)
│   ├── types/
│   │   └── index.ts                    (TypeScript definitions)
│   ├── hooks/
│   │   └── useAutoLogout.ts
│   ├── App.tsx
│   └── main.tsx
├── public/
├── package.json
├── tsconfig.json
├── tailwind.config.js
├── vite.config.ts
└── README.md
```

## 🚀 Getting Started

### Prerequisites
- Node.js 16+ 
- npm or yarn
- Git
- Firebase account

### Installation

1. **Clone the repository:**
```bash
git clone https://github.com/irfanhasan539/accounts-app.git
cd accounts-app
```

2. **Install dependencies:**
```bash
npm install
```

3. **Configure Firebase:**
   - Update `src/services/firebase.ts` with your Firebase credentials
   - Or set environment variables in `.env.local`:
   ```
   VITE_FIREBASE_API_KEY=your_api_key
   VITE_FIREBASE_AUTH_DOMAIN=your_auth_domain
   VITE_FIREBASE_PROJECT_ID=your_project_id
   VITE_FIREBASE_STORAGE_BUCKET=your_storage_bucket
   VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
   VITE_FIREBASE_APP_ID=your_app_id
   ```

4. **Start development server:**
```bash
npm run dev
```

5. **Open browser:**
   - Visit: `http://localhost:5173` (or the port shown in terminal)
   - Default login: `admin@thriftify.local` / (check your admin password)

### Build for Production
```bash
npm run build
npm run preview
```

## 📱 Phone Number Features

### Input Formatting
Phone numbers are formatted in real-time as the user types:
```
1 → "1"
12 → "12"
123 → "(123)"
1234 → "(123) 4"
12345 → "(123) 45"
123456 → "(123) 456"
1234567 → "(123) 456-7"
12345678 → "(123) 456-78"
123456789 → "(123) 456-789"
1234567890 → "(123) 456-7890"
```

### Validation Rules
- **Required:** Optional field
- **Minimum Digits:** 10
- **Maximum Digits:** 15+ (international support)
- **Allowed Characters:** 0-9 only (formatting characters auto-added)

### Storage Format
- **Database:** Raw digits only `"1234567890"`
- **Display:** Formatted string `"(123) 456-7890"`
- **International:** `"+44 (123) 456-7890"`

### Phone Utilities
```typescript
import {
  formatPhoneInput,           // Real-time formatting
  formatPhoneForDisplay,      // Display formatting
  extractPhoneDigits,         // Get raw digits
  validatePhoneNumber,        // Validate phone
  getPhoneErrorMessage,       // Get error message
  PHONE_CONFIG               // Configuration constants
} from '../../utils/phoneUtils';
```

## 🔐 Default Admin Credentials

```
Username: Halalthyislam
Email: admin@thriftify.local
Password: (Set in Firebase or environment)
```

## 📋 Usage Examples

### Adding a User with Phone
1. Click "Add New User" button
2. Fill in: Name, Username, Email, Password
3. Enter phone number (optional): Formats as you type
4. Click "Add User"
5. Phone saved as raw digits in database

### Editing User Phone
1. Click "Edit" on user
2. Modify phone number field
3. Click "Update User"
4. Phone number updated in database

### Viewing User Details
1. Click on user row
2. Phone displays formatted with icon
3. All other details shown

## 🎯 Project Features by Component

### AddUserModal
- ✅ User creation form
- ✅ Phone number field with formatting
- ✅ Real-time phone validation
- ✅ Input validation
- ✅ Error handling

### EditUserModal
- ✅ Edit existing user details
- ✅ Phone number editing with formatting
- ✅ Optional password change
- ✅ Account status toggle

### UserDetailsModal
- ✅ View user information
- ✅ Display formatted phone number
- ✅ Show transaction history
- ✅ Display admin notes
- ✅ Financial summary

### AdminDashboard
- ✅ User management
- ✅ Transaction management
- ✅ Dashboard statistics
- ✅ User search

## 🧪 Testing

### Test the Phone Field:
1. Start dev server: `npm run dev`
2. Login with admin credentials
3. Click "Add New User"
4. Test phone field:
   - Type "9876543210" → Formats to "(987) 654-3210"
   - Type "441234567890" → Formats to "+44 (123) 456-7890"
   - Leave empty (optional)
5. Click "Add User"
6. Verify phone appears formatted in user details

### Test Validation:
- Less than 10 digits → Error shown
- Invalid characters → Auto-filtered
- Valid format → Accepted and saved

## 📚 Documentation Files

| Document | Purpose |
|----------|---------|
| [DOCUMENTATION_INDEX.md](DOCUMENTATION_INDEX.md) | Complete documentation guide |
| [PHONE_FIELD_COMPLETE_SUMMARY.md](PHONE_FIELD_COMPLETE_SUMMARY.md) | Phone field implementation details |
| [PHONE_FIELD_QUICK_REFERENCE.md](PHONE_FIELD_QUICK_REFERENCE.md) | Quick reference for developers |
| [MOBILE_NUMBER_ANALYSIS_COMPLETE.md](MOBILE_NUMBER_ANALYSIS_COMPLETE.md) | In-depth technical analysis |

## 🔧 Configuration

### Environment Variables
Create `.env.local` file:
```
VITE_FIREBASE_API_KEY=your_key
VITE_FIREBASE_AUTH_DOMAIN=your_domain
VITE_FIREBASE_PROJECT_ID=your_project
VITE_FIREBASE_STORAGE_BUCKET=your_bucket
VITE_FIREBASE_MESSAGING_SENDER_ID=your_id
VITE_FIREBASE_APP_ID=your_app_id
```

### Phone Configuration
Edit `src/utils/phoneUtils.ts`:
```typescript
PHONE_CONFIG = {
  MIN_DIGITS: 10,
  MAX_LENGTH: 25,
  PLACEHOLDER: '(123) 456-7890',
  VALIDATION_MESSAGE: 'Please enter a valid phone number (at least 10 digits)'
}
```

## 🐛 Troubleshooting

### Phone field not formatting?
- Check `phoneUtils.ts` is imported
- Verify `handleInputChange` calls `formatPhoneInput()`
- Check browser console for errors

### Phone not saving?
- Verify `extractPhoneDigits()` is used before saving
- Check Firebase rules allow write access
- Check network tab for API errors

### TypeScript errors?
- Run `npm install` to ensure all types are installed
- Check `tsconfig.json` is properly configured
- Clear cache: `rm -rf node_modules && npm install`

## 📈 Performance

- ✅ Optimized components with React.FC
- ✅ No unnecessary re-renders
- ✅ Lazy loading where applicable
- ✅ Efficient state management
- ✅ Minimal bundle size

## 🔐 Security

- ✅ Password hashing with bcryptjs
- ✅ Firebase authentication
- ✅ Input validation and sanitization
- ✅ Protected admin routes
- ✅ Secure data storage

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/AmazingFeature`
3. Commit changes: `git commit -m 'Add AmazingFeature'`
4. Push to branch: `git push origin feature/AmazingFeature`
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 📞 Support

For issues, questions, or suggestions:
1. Check the documentation files
2. Review the quick reference guide
3. Check existing GitHub issues
4. Create a new issue with detailed description

## 🎉 Acknowledgments

- React and Vite communities
- Firebase for backend services
- Tailwind CSS for styling
- Lucide React for icons
- All contributors

---

**Version:** 1.0.0  
**Last Updated:** January 17, 2026  
**Status:** Production Ready ✅

**Happy Coding! 🚀**
