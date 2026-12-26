🛠️ AI Munim: Conversational Khata & Operations Agent for CNC Workshops

An end-to-end, ₹0 self-hosted AI Operations & Khata (Ledger) Agent built for my father's CNC Woodwork & Moulding manufacturing shop. It converts handwritten shop parchis (bills), Hinglish voice notes, and text messages on Telegram into structured Google Sheets records—with human-in-the-loop verification.

🚨 The Problem

Traditional woodwork and CNC workshops rely on handwritten paper bills (parchis), phone calls, and manual ledgers (khata). Shop floor operators don't use complex ERPs, leading to:
• 45–60 minutes lost daily in manual data entry and calculating pending balances (baaki hisaab).
• Confusion between similar customer names (e.g., Ramesh, Ramesh ji, Ramesh Chauhan).
• Missed transport (kiraya) or GST splits and accidental duplicate entries.

💡 The Solution

A multimodal AI agent on Telegram powered by n8n (Docker), Google Gemini, and Google Sheets:
• Multimodal Intake: Accepts handwritten parchi photos (OCR), Hinglish voice notes (audio transcription), and text commands.
• Human-in-the-Loop Guardrails: Never writes blindly to the database—sends an extracted preview with clickable Confirm & Save / Edit inline buttons.
• Smart Name Disambiguation: Prompts with Yes / No inline buttons when similar names exist in the ledger so distinct customers aren't merged by mistake.
• Natural Language Queries & Updates: Operators update status by customer name ("Ramesh ji ka kaam ho gaya") or check pending balances without remembering Bill IDs.

⏱️ Impact & Time Saved

• Manual Entry Time: Reduced from ~45 mins/day to < 2 mins/day (95% time saved).
• Running Cost: ₹0/month (self-hosted n8n on Docker + Cloudflare Tunnel + Gemini Free Tier).

🏗️ System Architecture

Show Code
Download diagram SVG

🧩 Challenges I Solved (Production Edge Cases)

1. Preventing Hallucinated Entries: Added a mandatory confirmation preview with Telegram Inline Keyboards before any photo or voice entry touches Google Sheets.
2. Name Ambiguity (Ramesh vs Ramesh ji): Built strict disambiguation rules with clickable Yes/No buttons instead of blind fuzzy merging.
3. Partial Row Overwrites: Isolated update fields in n8n's Google Sheets tool (Bill_ID + target columns only) so status updates never wipe existing item or address data.
4. Duplicate Bill Protection: Tracked Telegram Photo_File_ID and party+date+amount checks to block double deductions.
5. Fault Tolerance: Added automatic retries (3x) on Google Sheets API calls and a clean fallback error handler.
