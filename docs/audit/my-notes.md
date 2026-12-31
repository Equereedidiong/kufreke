1 Quote one line from your PRD that, if deleted, would force the agent to guess. What would it guess?

Answer:  
If I deleted this part of my PRD, I think the agents would be forcved to guess:

#Copied From LINE 102 (kufreke_prd_v3_0.md)

Free Testing Tier & Monthly Upload Limit: 5 free uploads per month per user, with a visible dashboard counter resetting at `00:00` on the 1st of each month in West Africa Time (`WAT / UTC+1`)

This part helps direct the agent on how many uploads is restricted to every user especially on the free tier. 

2 Quote your user journey and your user flow. Explain the difference using your own app.

Answer: 
#Copied from LINE 67-89 (kufreke_prd_v3_0.md)

User Journey VS User Flows

"#### User Journey (Emotions and Frustrations)

**Persona: Dr. Tunde Adeyemi, Monthly Call Roster**

| Stage | What Happens | Feeling | Frustration or Relief |
| :--- | :--- | :--- | :--- |
| **1. Roster arrives** | Next month's roster is shared in his department WhatsApp group as an Excel file and a notice-board photo. | Anxious & overwhelmed | Dreads squinting through tiny cells to find every date he is on duty before Monday morning. |

| **2. Opens Kufreke** | Opens the Kufreke web link in his mobile browser, signs in with Google, and sees `"5 free uploads left"`. | Relieved & hopeful | Relieved he does not have to download a native app; briefly cautious about granting Calendar permissions. |

| **3. Uploads & enters name** | Sees a duplicate-schedule warning banner, selects the roster file (under 5 MB, 10 pages/sheets), and types `"Dr. Adeyemi"` as written on the sheet. | Focused | Wants to be sure the AI looks for the exact title/name format used on this specific sheet. |

| **4. Reviews single match list** | Sees 14 extracted call shifts in a single list; spots 1 row marked `"Check this"` that belongs to `"Dr. A. Adeyemi"` and removes it. | Cautious, then confident | Briefly annoyed by the false match, then reassured that nothing touches his calendar until he confirms. |

| **5. Configures reminders & syncs** | Adds two custom reminders (`1 day before` and `2 hours before`) and taps **Add to Google Calendar**. | Reassured | Wants confirmation that all local times (`WAT`) and reminders transferred cleanly. |

| **6. Sees completion** | Sees `"13 events added to Google Calendar"` and knows his file and extracted rows have been deleted once sync finished. | Satisfied & at peace | Opens Google Calendar once to verify, then relaxes for the month ahead. |

#### User Flow (Steps Only)

1. Open the Kufreke web application.

2. Select **Register / Sign In**, enter primary registration name, authenticate with Google, and grant Google Calendar access.

3. Land on the Dashboard and view remaining monthly free-tier uploads (`5 of 5 left`).

4. Select **Upload Schedule**, review the duplicate-schedule warning banner, choose a file (`JPG`, `PNG`, `PDF`, `DOC`, `DOCX`, `XLS`, or `XLSX` up to 5 MB and 10 pages/sheets), and enter the exact target name as written on that document.

5. Kufreke validates file type, file size ($\le 5\text{ MB}$), and page/sheet count ($\le 10\text{ pages}$/sheets).

6. Kufreke runs AI OCR/document extraction, matches the entered target name (and disambiguates multi-person or OCR-variant matches), and defaults omitted years/time zones to the user's current year (flagged `"Check this"`) and local time (`WAT / UTC+1`).

7. Review all extracted matches in a single list: confirm valid rows, edit any unclear fields, or remove false matches.

8. Configure one or more custom reminder lead times for the batch (defaulting to `1 day before` if unchanged).

9. Select **Add to Google Calendar**.

10. Kufreke writes confirmed events with custom reminders to the user's primary Google Calendar; once the user confirms matches and Google Calendar sync finishes, Kufreke deletes the uploaded file and extracted items, decrements the monthly upload counter (if not already consumed on a legible scan), and displays the on-screen completion summary (retaining items up to 24 hours only if sync fails and needs retry or if abandoned mid-review).

USER FLOWS AND USER JOURNEY DIFFERENCE:

The user flow of the kufreke app heavily seperates itself from the user hourney by showing the steps Dr. Tunde Adeyemi takes to be able to extract his schedule from his roster and map them to google. In this flow we see the steps that he would have to perform to be able to correctlky scehdule a remindr events on google calendar. 

This is different form the user journey because the user journey shows the frustartions and emotion he goes through from when his roster is realesed at work to when he finally is able to get a schedule out of it on the kufreke app. 

3 Pick one must have feature. Quote its done when condition. How would you check it is truly done?

Answer:
One must have Features is the Free Tier Counter:

Its done when condition is quoted below:

#Copied From LINE 129 (kufreke_prd_v3_0.md)


"A new user sees "5 uploads left"; after 3 valid scans (including legible scans where the typed name is not found, per E1) sees "2 uploads left"; at 0 left, the upload button is disabled with "You have used all 5 free uploads this month" and displays the upgrade path placeholder (S8); at 00:00 WAT on the 1st of the next month, the counter resets to "5 uploads left". Failed/unreadable file scans or transient AI errors refund the count ([ASSUMPTION A13])."

How I would check if its done?

I would check if it is done when the counter for upload starts from 5 and then drops by 1 for each upload made by the user. this means that a user wiht 3 sucessful uploads would have 2 left and a user with 5 sucessful uploads will have 0 uploads left until he subscribes for a paid version or waits till his limits resets the following month. 

4 Name two things you kept out of your PRD on purpose. Where does each one live instead, and why?

Answer:
I kept all codebase guardrails out of the PRD, The PRD should decsribe what we intend to build IfI had added sections about how to build it 
that included infrastruture and others, it might be locking in decisions that should be made later. 

#Copied From LINE 129 (kufreke_prd_v3_0.md)

"* Agent Build Instructions: AGENTS.md (owns HOW TO BEHAVE WHILE BUILDING; points here for WHAT and WHY)."
5 Quote your migration rule and your Git rule from agent.md. What could go wrong for your users without each one?

Answer: 
My migration Rule:

""Migrations (create only; never apply): pnpm prisma migrate dev --create-only" and "Applying/running DB migrations (agent may create --create-only SQL; user applies)."

Without my migration rule the sgent could make changes in ways that my disrupt the normal way I would have wanted to make then or even delete tables that are important just 
so it could complete execution of its tasks. 

My Git Rule:

""Never run git push or open PRs (feature-branch commits only; user pushes/opens PRs)." (plus Ask First on git init)""

Without the Agent could deploy unreviewed code to the branch.

6 Name one conflict your conflict audit found. Which file owns that topic now, and why that file?

Answer:
One conflict audit that was found was that of an Automatic calendar write VS Manual calendar writes

So the initial idea was to have the schedules extracted and then written to the users calendar, but that conflicted as we brainstormed to realise that the user needed to asctually review all scehdules to ensure that they were the right ones before mapping it to their calendar.

#Copied From LINE 31 (kufreke_prd_v3_0.md)
"Strict Human-in-the-Loop Gate: Zero events reach Google Calendar without explicit user confirmation."

The file that owns this topic now the the PRD, and the reason sis because gating the schedule mapping by the web app should be a user centric feature and a core product requirement. 

7 Pick one skill. Explain its load when and skip when lines. What happens to your tokens if those lines are removed?

Answer:
Skill picked: kufreke-google-calendar-sync 
Load When: This skills loads when the agents need to build functions like google sign in, calendar consents, events creation, rteminders and sync.
What happens if thise lines are remove: The skill will get loaded for unrelated work and this would mean burning token that would have been used to 
build or plan other areas of the application. 

8 Describe the non-happy path your sensitive skill handles. Walk through what the user sees.

Answer:
The non happy path my user sees concerns  what happens when they are about to map a schedule to google calendar, A list of things 
could of wrong here and one of them includes a failed network. 

Two itesm gone but the other two left hanging, What the kefreke google calendar does is that it hold the other items for 24 hours such that when the users network returnes they could remap it to their google calendar,and if the session expires they could just re-authenticate and then per item idempotency would map the left over 2 items wihtout including the previuosly synced items onto their geegle calendar. 

If however they do not re-upload and a 24 hour window had passed the items woul expire and they would need to upload them again from the feedback log of expired messages.

How does this fit into an unhappy path? 

A user could actually have it such that 4 items that need to be on the Google calendar would need to be mapped but only two went through and then the other two refuses to go through, the user could then have to  

9 Why is agent.md in the root folder and not in docs?

Answer:
Agent.md defines the rules that govern how the agent behave during the build of the entire app, it6 is read first on every call so that it governs how it behaves during the course of our workflows using the agent. This is kepot in the root folder because Agents read folders from the root forst befor diving into other foled structure in the File system.

10 Use the tailor shop analogy. In your project, what is the customer's order, what are the shop rules, and what is one sewing recipe?

Answer:
Customer Order = Kufreke App 
Shop Rules =  AGENTS.md
Sewing Recipe = Skills.md for specific clothing

11 Name one decision where you chose differently from what the AI suggested. Why did you choose that?

Answer:
I had decided that in my Idea.md that I was going to have schedule extracted by OCR and then mapped into the users calendar, 
AI auggested that that I include apple calendar, google, etc but I choose to stick with Gmail and this was to make sure the app was lightweighted and we were complicating with alot of integrations for version 1.0 of the product. 

12 Compare your idea note from Step 1 with your final PRD. Name two things that changed and why.

Answer:
1. In Idea.md I mentioned that each names extracted from the uploaded schedules and then mapped to the calendar, but this changed because we then relaized that a schedule could contain Dr. Adeyemi in one file and Dr. yemi in another, so tre user would need to manually check the schedule to find out if the names extracted was corrected before then mapping to google calendar.

2. Review peocess: In the Idea.md file the was automatically meant to send the extracted names and time to the calendar app, but because AI is Imperfect we decided to add the double check human manual layer to make sure wrong names are not mapped to a users calendar especially when it is reading from images that might not be clear enough.