# Myers Demolition - Setup & Teams Integration Guide

## Quick Deploy to Phone (5 Minutes)

### Step 1: Install Node.js
- Download from https://nodejs.org (LTS version)

### Step 2: Open Terminal in Project Folder
```bash
cd myers-demolition-pwa
```

### Step 3: Install & Deploy
```bash
npm install
npx vercel
```

You'll get a URL like `myers-demolition-xyz.vercel.app`

### Step 4: Install on Phone
- **iPhone:** Open URL in Safari → Share → Add to Home Screen
- **Android:** Open URL in Chrome → Menu → Install App

---

## Microsoft Teams Integration (For Data Sync)

The app currently saves data locally on each phone. To sync across all employees and Teams, you need to add backend storage. Here are three recommended paths:

### Option A: Microsoft 365 / SharePoint (Best for Teams Integration)

This is the recommended path since you mentioned Teams. Data syncs to SharePoint lists that Teams can read.

**Setup:**
1. Create a SharePoint site for Myers Demolition
2. Create lists for: Inspections, Hours, Crew, Documents
3. Use Microsoft Graph API to read/write data
4. Embed the PWA as a Teams Tab

**To embed as Teams Tab:**
1. Go to https://dev.teams.microsoft.com/apps
2. Click "New app" → Configure manifest
3. Add a "Personal app" tab pointing to your Vercel URL
4. Or add to specific channels for each project

**Code modification needed:**
Replace the `setProjectData` calls with Microsoft Graph API calls:
```javascript
// Example: Save inspection to SharePoint
fetch('https://graph.microsoft.com/v1.0/sites/{site-id}/lists/Inspections/items', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${msalToken}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({ fields: inspectionData })
});
```

### Option B: Firebase (Easiest - Real-time Sync)

Free tier handles your team size easily.

**Setup:**
1. Go to firebase.google.com → Create project
2. Enable Firestore Database
3. Add SDK to app: `npm install firebase`
4. Replace local state with Firestore real-time listeners

Data syncs instantly across all phones. Can integrate with Teams via webhook notifications when new inspections are submitted.

### Option C: Power Apps + Power Automate (No Code)

If you want to stay 100% in Microsoft ecosystem with no developer work:

1. Recreate the app in Power Apps (mobile-friendly)
2. Use Power Automate to push notifications to Teams channels
3. Stores data automatically in SharePoint/Dataverse
4. Requires Microsoft 365 license (you already have)

This option requires less coding but rebuilding the app in Power Apps Studio.

---

## Recommended Path for Myers Demolition

Based on your needs (Teams integration, mobile-first, data sync):

**Phase 1 (NOW):** Deploy current PWA to Vercel for immediate field testing on phones

**Phase 2 (Next 2-4 weeks):** 
- Set up Firebase for instant data sync
- Add user authentication
- Test with one project (Shell) before rolling out

**Phase 3 (Long-term):** 
- Add Teams Tab integration
- Pipe completed inspections into Teams channels for visibility
- Connect to Microsoft Graph for SharePoint document storage
- Add Power BI dashboards for project metrics

---

## Current Features (Working Now)

✅ **Project Tabs:** Shell, Consol, Marianna (add more anytime)
✅ **Per-Project Tracking:** Each project has its own data
✅ **Demolition Safety Inspection:** 6 categories, 35+ check points
✅ **GPS Coordinates:** Captured on every inspection, hours entry, document upload
✅ **Hours Tracking:** Manual entry + GPS-tracked clock in/out
✅ **Crew Management:** Add team members, track total hours per person
✅ **JSA Upload:** PDFs, photos, signed documents
✅ **Document Library:** Permits, certifications, training records
✅ **Mobile-First Design:** Works on phones, tablets, desktops
✅ **Offline Support:** Works without internet (PWA)
✅ **Bottom Navigation:** Easy thumb-reach on mobile

---

## File Structure

```
myers-demolition-pwa/
├── public/
│   ├── icon-192.png    (App icon)
│   └── icon-512.png    (Larger icon)
├── src/
│   ├── MyersDemolitionApp.jsx  (Main app)
│   ├── main.jsx
│   └── index.css
├── index.html
├── vite.config.js      (PWA config)
├── package.json
└── README.md
```

---

## Customization

**Add a new project:** Just tap "+ Project" in the header

**Modify inspection checklist:** Edit `demolitionChecklist` in `MyersDemolitionApp.jsx`

**Change color scheme:** 
- Primary orange (#EA580C) → Find/replace in code
- Dark background (#1f2937) → Find/replace in code

**Add company logo:**
1. Place logo.png in `public/` folder
2. Reference in code: `<img src="/logo.png" />`

---

## Production Considerations

When you're ready to move beyond testing:

1. **Backend Database:** Don't ship to production without Firebase or Microsoft Graph integration - data only saves on individual phones currently

2. **User Authentication:** Add Microsoft Azure AD login (free with M365) so each person logs in with their work account

3. **Photo Storage:** Photos currently embed as base64 - move to Azure Blob Storage or Firebase Storage for performance

4. **Audit Trail:** Add immutable audit logs for safety compliance (OSHA documentation requirements)

5. **Push Notifications:** Add web push for safety alerts to all crew

---

## Support

For questions about Teams integration, Microsoft Graph setup, or scaling for production deployment, the next steps would be working with a developer to add the backend integration. The PWA shell you have now is the front-end foundation.
