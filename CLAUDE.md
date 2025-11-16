# AI Email Autoresponder - Make.com Automation Project

## Project Overview

This is a **no-code workflow automation project** built on the Make.com platform that implements an AI-powered email autoresponder system. The system automatically fetches emails from Gmail, filters out spam using AI, stores valid emails in Airtable, and generates intelligent AI-powered responses using client context and communication preferences.

**Status:** Initial implementation complete, single git commit baseline
**Technology Stack:** Make.com, Gmail API, OpenAI (GPT-4o/GPT-4o-mini), Airtable
**Owner/Client:** Brandon Hancock (brandon@brandonhancock.io)

---

## Project Purpose & Use Case

This automation system is designed to:

1. **Automate Email Intake** - Continuously fetch new emails from Gmail inbox
2. **Intelligent Spam Filtering** - Use AI (GPT-4o-mini) to distinguish legitimate inquiries from marketing spam
3. **Store Valid Correspondence** - Archive valid emails in Airtable database with full metadata
4. **Context-Aware Response Generation** - Generate professional email responses using:
   - Previous email conversation history
   - Client's business knowledge base
   - Client's preferred communication voice/style
5. **Draft Creation** - Automatically create draft responses in Gmail for human review before sending

This is ideal for content creators, influencers, or business owners who receive high volumes of emails and need intelligent assistance in managing inquiries while maintaining a consistent personal voice.

---

## What's Been Implemented

### Scenario 1: Email Fetch & Storage
**File:** `1) AI Email Autoresponder - Fetch & Store.json`

**Workflow:**
1. **Gmail Trigger** - Fetches up to 50 emails from inbox (filter: `smaller:5M label:inbox`)
2. **AI Spam Detection** - Processes emails through GPT-4o-mini with JSON output
   - Filters out: no-reply addresses, marketing, automated system emails
   - Keeps: personal messages, sponsorship requests, genuine inquiries
3. **Conditional Storage** - Creates Airtable records only for emails marked as `valid:true`

**Airtable Schema:**
- Email ID, Date, Sender, Recipients, Subject, Content

### Scenario 2: AI Response Generation & Draft Creation
**File:** `2) AI Email Autoresponder - Fetch & Draft AI Email.json`

**Workflow:**
1. **Airtable Trigger** - Watches for new email records in Airtable
2. **Context Gathering:**
   - Searches for previous emails from the same sender (up to 10 records)
   - Retrieves client's business knowledge base (hardcoded record: `rec437IC3lImDi1sm`)
   - Retrieves client's preferred communication style (hardcoded record: `reccNkYVNzaZvOf1R`)
3. **AI Response Generation** - Uses GPT-4o with:
   - Email content to respond to
   - Previous conversation history
   - Client's voice/style preferences
   - Business knowledge base
4. **Gmail Draft Creation** - Creates HTML-formatted draft email in Gmail Drafts folder

**Key Features:**
- Full conversation context awareness
- Maintains client's communication style consistency
- HTML-formatted responses
- Manual review step (drafts created for approval)

---

## Technical Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                       SCENARIO 1: Fetch & Store                      │
└─────────────────────────────────────────────────────────────────────┘

Gmail Inbox
    ↓
[Trigger] Fetch Emails (50 max, <5MB)
    ↓
[Module 3] GPT-4o-mini Spam Detection
    ├─ Input: Email sender + content
    ├─ Output: {valid: true/false} JSON
    └─ Logic: Reject no-reply/support, Accept sponsorships
    ↓
[Filter] Only Process Valid Emails
    ↓
[Module 5] Create Airtable Record
    └─ Store: Email ID, Date, Sender, Recipients, Subject, Content


┌─────────────────────────────────────────────────────────────────────┐
│                  SCENARIO 2: Generate & Draft Response              │
└─────────────────────────────────────────────────────────────────────┘

Airtable (Watch Emails Table)
    ↓
[Trigger] New Email Record Created
    ↓
[Module 3] Search Previous Emails
    └─ Find emails from same sender (10 max, sorted by date desc)
    ↓
[Module 4] Array Aggregator
    └─ Combine previous email content into array
    ↓
[Parallel Operations]
    ├─ [Module 5] Get Business Knowledge (hardcoded ID)
    └─ [Module 6] Get Voice Prompt (hardcoded ID)
    ↓
[Module 7] GPT-4o Response Generation
    ├─ Model: gpt-4o (full model, not mini)
    ├─ Max tokens: 2048
    ├─ Temperature: 1 (creative)
    └─ Output: HTML-formatted email response
    ↓
[Module 8] Create Gmail Draft
    └─ Draft sent to Drafts folder for review
```

### API & Database Connections

**Gmail API**
- Account: `brandon@brandonhancock.io`
- Permissions: Read emails, Create drafts

**OpenAI API**
- Account ID: 836586
- Models used:
  - Scenario 1: `gpt-4o-mini` (fast, cost-effective spam detection)
  - Scenario 2: `gpt-4o` (advanced reasoning for response generation)

**Airtable API**
- Account ID: 878027
- Base: "YouTube Database" (`appP2lZaElG4JD3nq`)
- Tables:
  - **Emails** - Incoming email records
  - **Knowledgebase** - Business information & context
  - **Voice of Client** - Communication style preferences

---

## What's Working

✓ **Email Fetching** - Reliably pulls emails from Gmail inbox
✓ **Spam Detection** - GPT-4o-mini effectively filters marketing vs. legitimate emails
✓ **Data Storage** - Emails correctly stored in Airtable with proper field mapping
✓ **Context Retrieval** - Previous email history search works correctly
✓ **Response Generation** - GPT-4o produces coherent, context-aware HTML responses
✓ **Draft Creation** - Drafts successfully created in Gmail Drafts folder
✓ **Authentication** - All OAuth connections (Gmail, OpenAI, Airtable) configured

---

## What's NOT Working / Known Issues

### Critical Issues

1. **Hardcoded Record IDs** ❌
   - Knowledgebase record ID: `rec437IC3lImDi1sm` (hardcoded in Module 5)
   - Voice prompt record ID: `reccNkYVNzaZvOf1R` (hardcoded in Module 6)
   - **Issue:** These IDs are specific to Brandon's Airtable base. New users must manually update these IDs in the Make.com scenario, or the system will fail with "Record not found" errors.
   - **Impact:** System is not portable - cannot be duplicated for other users without modification

2. **No Duplicate Email Prevention** ❌
   - The fetch trigger will re-process the same emails on subsequent runs if they're still in the inbox
   - **Issue:** No unique email ID tracking; emails could be stored multiple times
   - **Workaround Needed:** Implement email ID deduplication or add a "processed" flag to Airtable records

3. **No Error Handling/Notifications** ❌
   - System fails silently if API calls fail (OpenAI, Airtable, Gmail)
   - **Issue:** No visibility into failures; no retry logic; no alerting
   - **Impact:** Users won't know if emails are being missed or responses not created

4. **Temperature Setting Risk** ⚠️
   - Response generation uses temperature=1.0 (maximum creativity)
   - **Issue:** Can produce overly creative or inconsistent responses
   - **Recommendation:** Lower to 0.7-0.8 for more consistent, professional tone

### Moderate Issues

5. **Limited Context Window** ⚠️
   - Only fetches 10 previous emails from the same sender
   - **Issue:** With long conversation threads, may miss important context

6. **No Response Refinement Step** ⚠️
   - Drafts are created but not automatically reviewed or sent
   - **Issue:** Still requires manual review (by design), but no mechanism to log feedback or improve responses over time

7. **Account-Specific Configuration** ⚠️
   - Gmail account: hardcoded to `brandon@brandonhancock.io`
   - **Issue:** Cannot easily switch accounts or support multiple email addresses

8. **Missing Spam Category Granularity** ⚠️
   - Spam filter is binary (valid/invalid)
   - **Issue:** No categorization of valid emails (sponsorship vs. inquiry vs. complaint, etc.)

---

## What's Next to Do

### Priority 1: Make System Portable (High Impact)

1. **Parameterize Hardcoded IDs**
   - Create a "Configuration" table in Airtable with fields: base_id, knowledgebase_record_id, voice_record_id
   - Update Scenarios 1 & 2 to read configuration from Airtable instead of hardcoding IDs
   - **Impact:** System becomes reusable for other users with minimal configuration
   - **Effort:** Medium (requires scenario refactoring)

2. **Document Setup Instructions**
   - Create user guide with step-by-step setup for new users
   - Explain how to customize Airtable table structure and record IDs
   - Include configuration checklist
   - **Effort:** Low (documentation only)

### Priority 2: Add Data Integrity & Error Handling

3. **Implement Duplicate Prevention**
   - Add email ID deduplication logic
   - Create a "processed" flag in Airtable to mark emails already handled
   - **Options:**
     - Filter by email ID before storing
     - Use Airtable formula to prevent duplicates
     - Implement timestamp-based deduplication
   - **Effort:** Low-Medium

4. **Add Error Handling & Logging**
   - Create error notification workflow (email/webhook)
   - Log failed API calls with timestamps and error details
   - Implement retry logic for transient failures
   - **Effort:** Medium

### Priority 3: Improve Response Quality

5. **Optimize Temperature Settings**
   - Test different temperature values (0.5, 0.7, 0.8) to find optimal balance
   - Consider adding temperature as configurable parameter
   - **Effort:** Low

6. **Enhance Spam Detection Prompt**
   - Add more nuanced categories (sponsorship, inquiry, support request, feedback, etc.)
   - Implement response classification in Scenario 2
   - Store category in Airtable for filtering/analytics
   - **Effort:** Medium

7. **Implement Response Feedback Loop**
   - Add Airtable fields: response_sent, feedback_score, manual_edits
   - Create feedback mechanism to track which AI responses are used vs. rejected
   - Use feedback to refine prompts over time
   - **Effort:** Medium

### Priority 4: Advanced Features

8. **Multi-Account Support**
   - Parameterize Gmail account selection
   - Support multiple email addresses in single Airtable base
   - **Effort:** Medium

9. **Template System**
   - Allow different response templates based on email category
   - Store templates in Airtable
   - Select template based on email type
   - **Effort:** Medium

10. **Analytics Dashboard**
    - Create Airtable dashboard showing:
      - Emails received vs. processed vs. responded
      - Spam detection accuracy metrics
      - Response generation latency
      - Most common sender domains/categories
    - **Effort:** Low-Medium

11. **Rate Limiting & Cost Control**
    - Add Make.com rate limit controls to prevent API cost overages
    - Implement daily/monthly processing limits
    - Add cost tracking to Airtable
    - **Effort:** Low

---

## Getting Started / Running the Project

### Prerequisites
- Make.com account with API access to scenarios
- Gmail account with API credentials configured
- OpenAI API key with GPT-4o access
- Airtable workspace with "YouTube Database" base created

### Setup Steps

1. **Access Make.com Project**
   - Log in to Make.com
   - Import the two scenario JSON files
   - Verify all account connections are active

2. **Configure Airtable**
   - Create "YouTube Database" base (if not exists)
   - Create three tables: Emails, Knowledgebase, Voice of Client
   - Note the record IDs for knowledgebase and voice prompt
   - Update hardcoded IDs in Scenarios 1 & 2

3. **Enable Scenarios**
   - Set Scenario 1 to run on schedule (recommended: every 15-30 mins)
   - Keep Scenario 2 as trigger-based (on new Airtable records)
   - Test with sample emails

4. **Monitor Execution**
   - Check Make.com execution logs
   - Verify emails appear in Airtable
   - Review generated Gmail drafts

### Testing
```
Test Email Flow:
1. Send test email to brandon@brandonhancock.io
2. Wait for Scenario 1 to trigger (check Make.com logs)
3. Verify email appears in Airtable Emails table
4. Check Scenario 2 triggers automatically
5. Review generated draft in Gmail Drafts
6. Send test response to verify end-to-end functionality
```

---

## File Structure

```
ai-email-autoresponder-make-airtable-chatgpt/
├── 1) AI Email Autoresponder - Fetch & Store.json      [42 KB]
│   └── Scenario 1: Email fetching + spam filtering
├── 2) AI Email Autoresponder - Fetch & Draft AI Email.json [57 KB]
│   └── Scenario 2: Response generation + Gmail draft creation
├── CLAUDE.md                                             [THIS FILE]
│   └── Comprehensive project documentation
└── .git/
    └── First commit: Initial project setup
```

---

## Technology Stack Summary

| Component | Technology | Version/Model | Purpose |
|-----------|-----------|---------------|---------|
| **Workflow Engine** | Make.com | Latest | No-code automation platform |
| **Email** | Gmail API | v1 | Fetch emails, create drafts |
| **Spam Detection** | OpenAI GPT-4o-mini | gpt-4o-mini | Fast, cost-effective classification |
| **Response Generation** | OpenAI GPT-4o | gpt-4o | Advanced reasoning, HTML output |
| **Database** | Airtable | Latest | Store emails, configuration, preferences |
| **Authentication** | OAuth 2.0 | - | Gmail, OpenAI, Airtable connections |

---

## Known Limitations

1. **No multi-user support** - System is tightly coupled to Brandon's accounts
2. **No custom response rules** - All responses go through GPT-4o
3. **No scheduling control** - Email fetch interval set in Make.com (manual control)
4. **No sender whitelist/blacklist** - Uses only AI-based filtering
5. **No attachment handling** - Attachments stored as filename only, not processed
6. **No web UI** - Pure Make.com/Airtable interface
7. **Cost implications** - OpenAI API costs scale with email volume; no usage limits implemented

---

## Maintenance & Monitoring

### Regular Tasks
- [ ] Monitor Make.com execution logs for errors
- [ ] Check Airtable storage usage (API rate limits)
- [ ] Review OpenAI API costs and usage
- [ ] Verify Gmail authentication still valid
- [ ] Periodically review generated responses for quality

### Metrics to Track
- Emails received per day
- Spam detection accuracy (manual spot checks)
- Response generation latency (avg time in seconds)
- API error rates
- Cost per email processed

---

## Contact & Support

**Project Owner:** Brandon Hancock
**Email:** brandon@brandonhancock.io
**Platform:** Make.com
**Repository Branch:** claude/add-project-documentation-01Bax4zTnqet9nmDcSZu9m2G

For issues or questions, refer to Make.com documentation or contact OpenAI/Airtable support for specific API issues.

---

*Last Updated: November 16, 2025*
*Status: Initial Implementation Complete*
