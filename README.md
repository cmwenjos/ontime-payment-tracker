# On Time - Payment Tracking Application

A simple, elegant web application for tracking loans and payments between givers and payers.

## Features

### For Givers
- Create and manage multiple loans
- Track different loan types (Cash, Car, House, Hire Purchase)
- Set custom interest rates
- Monitor payment progress
- View outstanding balances

### For Payers
- View all active loans
- Track payment due dates
- Make payments and update balances
- Use payment calculator
- Monitor remaining balances
- **Create and manage savings plans**
- **Track savings goals with progress indicators**
- **Set target dates and amounts for savings**
- **Add contributions to savings plans**
- **View savings history**

### Savings Plans
- Create unlimited savings plans for any goal
- Choose from 11 preset categories (Emergency Fund, Vacation, Education, Car, House, Wedding, Gadgets, Business, Retirement, Gifts, Other)
- Set target amounts and dates
- Track progress with visual indicators
- Get suggested monthly savings amounts based on target date
- Add contributions anytime
- View contribution history
- Celebrate when goals are reached

### Payment Calculator
- Calculate monthly payments based on principal, interest rate, and duration
- See total interest and total amount payable
- Real-time calculations as you adjust values

## Getting Started

### Quick Start
1. Download or clone this repository
2. Open `ontime-app.html` in any modern web browser
3. No installation or server required!

### Usage

#### As a Giver
1. Click "I'm a Giver" on the home screen
2. Click "Create New Loan" 
3. Fill in the loan details:
   - Payer name
   - Loan type
   - Principal amount
   - Interest rate (annual percentage)
   - Duration in months
   - First payment due date
4. Track payments and balances from your dashboard

#### As a Payer
1. Click "I'm a Payer" on the home screen
2. View all your loans and balances
3. Click "Make Payment" on any loan to record a payment
4. Use the Payment Calculator to plan your payments
5. **Create Savings Plans:**
   - Click "My Savings Plans" button
   - Click "Create New Savings Plan"
   - Choose a category (Emergency Fund, Vacation, Car, House, etc.)
   - Set your target amount and optional target date
   - Add an optional initial contribution
   - Track your progress on the dashboard
6. **Add to Savings:**
   - Click "+ Add Savings" on any plan
   - Enter the amount you're saving
   - Add an optional note
   - Watch your progress grow!
7. **Monitor Progress:**
   - View all savings plans from the Payer Dashboard
   - See suggested monthly amounts to reach goals on time
   - Get celebration message when goals are reached

## Technologies Used

- **HTML5** - Structure
- **Tailwind CSS** - Styling
- **Vanilla JavaScript** - Functionality
- **LocalStorage** - Data persistence

## Data Storage

All data is stored locally in your browser using LocalStorage. This means:
- ✅ No server required
- ✅ Your data stays private on your device
- ✅ Works offline
- ⚠️ Data is specific to each browser
- ⚠️ Clearing browser data will delete all loans and payments

## Deployment to GitHub Pages

### Step 1: Create a GitHub Repository
1. Go to [GitHub](https://github.com) and sign in
2. Click the "+" icon in the top right and select "New repository"
3. Name your repository (e.g., "ontime-payment-tracker")
4. Choose "Public" if you want others to see it
5. Click "Create repository"

### Step 2: Upload Files
**Option A: Using GitHub Web Interface**
1. Click "uploading an existing file"
2. Drag and drop `ontime-app.html` and `README.md`
3. Scroll down and click "Commit changes"

**Option B: Using Git Command Line**
```bash
git init
git add ontime-app.html README.md
git commit -m "Initial commit: On Time payment tracker"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
git push -u origin main
```

### Step 3: Enable GitHub Pages
1. Go to your repository on GitHub
2. Click "Settings" tab
3. Scroll down to "Pages" in the left sidebar
4. Under "Source", select "main" branch
5. Click "Save"
6. Your site will be published at: `https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/ontime-app.html`

## Future Enhancements

Potential features for future versions:
- [ ] Multi-user support with authentication
- [ ] Email/SMS payment reminders
- [ ] Email/SMS savings milestones notifications
- [ ] Export data to PDF or CSV
- [ ] Payment history timeline
- [ ] Automatic payment scheduling
- [ ] Recurring savings contributions
- [ ] Savings plan templates
- [ ] Budget vs actual tracking
- [ ] Currency selection
- [ ] Mobile app version
- [ ] Cloud sync across devices
- [ ] Charts and analytics dashboard
- [ ] Shared savings plans (family goals)

## Browser Compatibility

Works on all modern browsers:
- Chrome (recommended)
- Firefox
- Safari
- Edge

## License

This project is open source and available under the MIT License.

## Support

For questions or issues, please open an issue on the GitHub repository.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

---

**Made with ❤️ for better financial tracking**
