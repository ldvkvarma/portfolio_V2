# Portfolio with Working Contact Form

A beautiful portfolio website with a fully functional contact form powered by Node.js and Express.

## Features

- **Modern Design**: Dark theme with animated particles and custom cursor
- **Responsive**: Works perfectly on all devices
- **Working Contact Form**: Sends emails directly to your inbox
- **Form Validation**: Client-side and server-side validation
- **User Feedback**: Success and error messages with loading states

## Setup Instructions

### 1. Install Dependencies

```bash
npm install
```

### 2. Configure Email

1. Copy the environment file:
   ```bash
   cp .env.example .env
   ```

2. Edit the `.env` file with your Gmail credentials:
   ```
   EMAIL_USER=your-gmail@gmail.com
   EMAIL_PASS=your-app-password
   ```

3. **Important**: You need to:
   - Enable 2-factor authentication on your Gmail account
   - Generate an App Password (not your regular password)
   - Go to: Google Account → Security → App Passwords → Generate

### 3. Start the Server

For development:
```bash
npm run dev
```

For production:
```bash
npm start
```

### 4. Access Your Portfolio

Open your browser and navigate to:
```
http://localhost:3000
```

## How It Works

1. **Frontend**: The contact form uses JavaScript to validate input and send data to the backend
2. **Backend**: Node.js/Express server receives the form data
3. **Email Service**: Uses Nodemailer with Gmail SMTP to send emails
4. **Feedback**: Shows success/error messages to the user

## File Structure

```
portfolio2/
├── portfolio.html      # Main portfolio page
├── server.js          # Node.js backend server
├── package.json       # Dependencies and scripts
├── .env.example       # Environment variables template
├── .env              # Your actual environment variables (create this)
└── README.md         # This file
```

## Customization

- **Email recipient**: Change `ldvkvarma@gmail.com` in `server.js` to your email
- **Port**: Modify the PORT variable in `.env` or use default 3000
- **Styling**: Edit the CSS in `portfolio.html` to customize the look

## Dependencies

- **express**: Web framework for Node.js
- **cors**: Enable CORS for API requests
- **nodemailer**: Send emails using Node.js
- **dotenv**: Load environment variables from .env file
- **nodemon**: Auto-restart server during development (dev dependency)

## Troubleshooting

### Email Not Sending
- Ensure you're using an App Password, not your regular Gmail password
- Check that 2-factor authentication is enabled
- Verify the email and password in `.env` are correct

### Server Not Starting
- Check if port 3000 is already in use
- Try a different port by setting PORT=3001 in `.env`

### Form Not Working
- Check browser console for JavaScript errors
- Ensure the server is running
- Verify the form is submitting to `/api/contact`

## License

MIT License - feel free to use this for your own portfolio!
