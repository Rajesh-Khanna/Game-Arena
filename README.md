# Games Arena - Catalog

A modern, responsive web application for cataloging games and punishments with real-time filtering capabilities. Data is loaded from Google Sheets for easy management.

## 🚀 Features

- **Dual Catalogs**: Separate tabs for Games and Punishments
- **Real-time Filtering**: Filter by multiple criteria simultaneously
- **Modern UI**: Clean, responsive design that works on all devices
- **Google Sheets Integration**: Easy data management through spreadsheets
- **Status Management**: Track approval status of entries
- **Tag System**: Flexible tagging for better categorization

## 📋 Setup Instructions

### 1. Create Google Spreadsheet

Create a new Google Spreadsheet with exactly **2 sheets**:

#### Sheet 1: "Games" 
Required columns (exact names):
- `Name` - Game name
- `author` - Who added/created the game
- `date added` - When it was added (YYYY-MM-DD format recommended)
- `status` - Either "approved" or "pending_review"
- `Num of people min` - Minimum number of players (number)
- `Num of people maximum` - Maximum number of players (number)
- `tags` - Comma-separated list of tags (e.g., "online, strategy, quick")
- `Description` - How to play the game

#### Sheet 2: "Punishments"
Required columns (exact names):
- `Name` - Punishment name
- `author` - Who added the punishment
- `date added` - When it was added (YYYY-MM-DD format recommended)
- `status` - Either "approved" or "pending_review"
- `tags` - Comma-separated list of tags (e.g., "embarrassing, risky, public")
- `Description` - What the punishment involves

### 2. Make Spreadsheet Public

1. Click "Share" button in your Google Sheet
2. Change access to "Anyone with the link can view"
3. Copy the spreadsheet ID from the URL
   - URL format: `https://docs.google.com/spreadsheets/d/SPREADSHEET_ID/edit`
   - Extract the `SPREADSHEET_ID` part

### 3. Configure the Application

#### Option A: Using Google Sheets API (Recommended for production)
1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select existing one
3. Enable the Google Sheets API
4. Create credentials (API Key)
5. In `index.html`, update:
   ```javascript
   const SPREADSHEET_ID = 'your_actual_spreadsheet_id_here';
   ```
6. Replace `YOUR_API_KEY_HERE` with your actual API key

#### Option B: Public CSV Export (Simple but limited)
For a simpler setup without API keys, you can modify the code to use CSV export URLs:
- Games: `https://docs.google.com/spreadsheets/d/SPREADSHEET_ID/export?format=csv&gid=0`
- Punishments: `https://docs.google.com/spreadsheets/d/SPREADSHEET_ID/export?format=csv&gid=SHEET_ID`

### 4. Create Google Forms for Submissions

Create two Google Forms to allow users to submit new games and punishments:

#### Games Submission Form:
1. Create a new Google Form
2. Set title: "Submit a New Game - Games Arena"
3. Add the following questions (see detailed question list below)
4. Configure form to save responses to your Games sheet
5. Copy the form URL and update `GAMES_FORM_URL` in the JavaScript

#### Punishments Submission Form:
1. Create a new Google Form  
2. Set title: "Submit a Punishment/Challenge - Games Arena"
3. Add the following questions (see detailed question list below)
4. Configure form to save responses to your Punishments sheet
5. Copy the form URL and update `PUNISHMENTS_FORM_URL` in the JavaScript

### 5. Deploy

Simply host the `index.html` file on any web server or open it directly in a browser.

## 📊 Sample Data

### Games Sample:
| Name | author | date added | status | Num of people min | Num of people maximum | tags | Description |
|------|--------|------------|--------|-------------------|----------------------|------|-------------|
| Charades | Classic Game | 2024-01-15 | approved | 4 | 12 | offline, acting, party, quick | Act out words or phrases without speaking while others guess what you're trying to convey. |
| Among Us | InnerSloth | 2024-01-16 | approved | 4 | 10 | online, strategy, deception, mobile | Work together to complete tasks while trying to identify the impostor among the crew. |

### Punishments Sample:
| Name | author | date added | status | tags | Description |
|------|--------|------------|--------|------|-------------|
| Sing a Song | Party Classic | 2024-01-15 | approved | embarrassing, public, harmless | Sing your favorite song in front of everyone, with full enthusiasm and gestures. |
| Truth Question | Traditional | 2024-01-16 | approved | online, offline, revealing, mild | Answer a personal question honestly that others get to choose. |

## 🏷️ Suggested Tags

### Games Tags:
- **Platform**: `online`, `offline`, `mobile`, `desktop`
- **Duration**: `quick` (< 30 min), `medium` (30-60 min), `long` (> 60 min)
- **Type**: `strategy`, `party`, `trivia`, `physical`, `creative`, `educational`
- **Setting**: `indoor`, `outdoor`, `public`, `private`
- **Interaction**: `competitive`, `cooperative`, `team-based`, `individual`

### Punishment Tags:
- **Intensity**: `mild`, `moderate`, `intense`
- **Type**: `embarrassing`, `physical`, `creative`, `revealing`
- **Risk Level**: `safe`, `risky`, `extreme`
- **Location**: `public`, `private`, `outdoor`, `indoor`
- **Platform**: `online`, `offline`

## 🎨 Customization

### Colors and Styling
The CSS uses CSS custom properties. You can easily customize colors by modifying the gradient and color values in the `<style>` section.

### Adding New Filter Criteria
1. Add new input fields in the filter sections
2. Update the filter functions (`filterGames()`, `filterPunishments()`)
3. Add the new criteria to the `clearFilters()` function

### Extending Data Structure
To add new columns:
1. Add the column to your Google Sheet
2. Update the parsing functions (`parseGamesData()`, `parsePunishmentsData()`)
3. Modify the card creation functions to display the new data

## 🔧 Troubleshooting

### Common Issues:

1. **"Using sample data" message**: 
   - Check that your SPREADSHEET_ID is correct
   - Ensure the sheet is publicly accessible
   - Verify API key is valid (if using API method)

2. **No data showing**:
   - Check browser console for errors
   - Verify sheet names are exactly "Games" and "Punishments"
   - Ensure column headers match exactly as specified

3. **Filtering not working**:
   - Check that your data types match expectations (numbers for people counts)
   - Ensure tags are comma-separated without extra spaces

## 📱 Browser Compatibility

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## 🤝 Contributing

To add new games or punishments:
1. Add entries directly to the Google Sheet
2. Set status to "pending_review" for moderation
3. Use appropriate tags for better discoverability
4. Provide clear, concise descriptions

## 📝 Google Forms Questions

### 🎮 Games Submission Form Questions

**Form Title:** "Submit a New Game - Games Arena"
**Description:** "Help us expand our games catalog! Submit your favorite games for others to discover and enjoy."

1. **Game Name** *(Required - Short Answer)*
   - "What's the name of the game?"

2. **Your Name/Handle** *(Required - Short Answer)*
   - "What name should we credit you as?"

3. **Minimum Number of Players** *(Required - Short Answer)*
   - "What's the minimum number of people needed to play?"
   - Validation: Must be a number

4. **Maximum Number of Players** *(Optional - Short Answer)*
   - "What's the maximum number of people who can play?"
   - Validation: Must be a number

5. **Game Tags** *(Required - Multiple Choice - Allow multiple)*
   - Options: Online, Offline, Mobile, Desktop, Quick (<30 min), Medium (30-60 min), Long (>60 min), Strategy, Party, Trivia, Physical, Creative, Educational, Indoor, Outdoor, Public setting, Private setting, Competitive, Cooperative, Team-based, Individual, Requires materials, No materials needed

6. **Additional Tags** *(Optional - Short Answer)*
   - "Any other tags not listed above? (comma-separated)"

7. **Game Description** *(Required - Paragraph)*
   - "How do you play this game? Include setup, rules, and win conditions."

8. **Why is this game fun?** *(Optional - Paragraph)*
   - "What makes this game enjoyable?"

9. **Difficulty Level** *(Required - Multiple Choice)*
   - Options: Easy (5 min to learn), Medium (10-15 min to explain), Hard (significant explanation needed)

10. **Age Appropriateness** *(Optional - Short Answer)*
    - "Recommended minimum age (leave blank if suitable for all ages)"

### 🔥 Punishments Submission Form Questions

**Form Title:** "Submit a Punishment/Challenge - Games Arena"
**Description:** "Add creative and fun punishments/challenges to our catalog. Keep it fun and safe!"

1. **Punishment/Challenge Name** *(Required - Short Answer)*
   - "What's the name of this punishment/challenge?"

2. **Your Name/Handle** *(Required - Short Answer)*
   - "What name should we credit you as?"

3. **Punishment Tags** *(Required - Multiple Choice - Allow multiple)*
   - Options: Online, Offline, Embarrassing, Physical, Creative, Revealing, Mild, Moderate, Intense, Safe, Risky, Public setting, Private setting, Indoor, Outdoor, Requires materials, No materials needed, Quick (<5 min), Medium (5-15 min), Long (>15 min)

4. **Additional Tags** *(Optional - Short Answer)*
   - "Any other tags not listed above? (comma-separated)"

5. **Punishment Description** *(Required - Paragraph)*
   - "Describe exactly what the person has to do"

6. **Safety Level** *(Required - Multiple Choice)*
   - Options: Completely Safe, Low Risk (minor embarrassment), Moderate Risk (some physical/public embarrassment), High Risk (significant challenge/major embarrassment)

7. **Setting Requirements** *(Optional - Multiple Choice)*
   - Options: Anywhere, Private space only, Public space required, Outdoor needed, Indoor needed, Online/video call, Specific location needed

8. **Materials Needed** *(Optional - Short Answer)*
   - "What materials or props are required? (write 'None' if nothing needed)"

9. **Duration** *(Optional - Short Answer)*
   - "How long should this punishment last?"

10. **Age Appropriateness** *(Required - Multiple Choice)*
    - Options: All ages, Teens and adults (13+), Adults only (18+), Mature adults (21+)

11. **Intensity Warning** *(Optional - Paragraph)*
    - "Any warnings or considerations for this punishment?"

### 🔗 Form Setup Instructions

1. **Create the Forms:**
   - Go to [Google Forms](https://forms.google.com)
   - Create two separate forms using the questions above
   - Make sure question names match your spreadsheet columns

2. **Link Forms to Spreadsheet:**
   - In each form, click "Responses" tab
   - Click the Google Sheets icon to create/link to your spreadsheet
   - Choose your existing Games Arena spreadsheet
   - Select the appropriate sheet (Games/Punishments)

3. **Configure Auto-Population:**
   - Add a "date added" field that auto-populates with today's date
   - Set "status" to default to "pending_review"
   - Consider using Google Apps Script for advanced automation

4. **Update the Website:**
   - Copy each form's sharing URL
   - Update `GAMES_FORM_URL` and `PUNISHMENTS_FORM_URL` in the JavaScript
   - Test the form links on your website

## 📄 License

This project is open source and available under the MIT License.
