# AI Workflow Lead Generation - Complete Workflow

Execute this workflow to find and analyze leads for AI workflow automation products.


**IMPORTANT:** Keep output concise and well-organized:

1. **Use clear phase markers:**
   ```
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   🔍 PHASE 2: Executing XPOZ Searches
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
   ```

2. **Show progress, not details:**
   - ✓ "Found 127 users" (good)
   - ✗ Don't show all 127 usernames (bad)

3. **Minimize tool call output:**
   - Show you're calling the tool: "Calling mcp__xpoz__getTwitterUsersByKeywords..."
   - Show key result: "✓ Downloaded to temp/raw_buyer_intent.csv (127 rows)"
   - Don't show full JSON responses

4. **When writing Python code:**
   - Show you're writing it: "Writing Python script: temp/process_leads.py"
   - Don't display the full code in chat (it's saved to file, visible in explorer)
   - Show execution result: "✓ Processed 183 users, 47 qualified"

5. **For LLM analysis:**
   - Show you're analyzing: "Analyzing lead 1/10: @username"
   - Show key insights in a concise box (not paragraphs)
   - Example format:
   ```
   Lead 1: @john_startup (Score: 91.2)
   Intent: 9/10 | Urgency: 9/10 | Sentiment: Frustrated
   Pain: Manual data entry (20hrs/week)
   Approach: ROI calculator, quick demo
   ```

6. **Keep output clear:**
   - Use emojis for visual markers: 🔍 📥 💻 🧠 💾 📊
   - Use checkmarks for completed steps: ✓
   - Number progress: "Strategy 1/3", "Lead 3/10"
   - Use short summaries, not walls of text

**Remember:** Show what's happening without excessive detail. Files being created are visible in the explorer panel.

---

## Step 1: Read Configuration Files

Read these files to understand the complete workflow:
- `config/search_config.yaml` - Search strategies and keywords
- `config/analysis_prompt.txt` - LLM analysis instructions
- `config/output_template.yaml` - Output format specification

## Step 2: Execute XPOZ Searches

For each strategy in `search_config.yaml`:

1. Build query from keywords using the query_operator (OR combines them)
2. Calculate date range:
!remeber the year is 2026!
   - `startDate` = today - minus 60 days
   - `endDate` = today
3. Call `mcp__xpoz__getTwitterUsersByKeywords` with:
   - query: built from keywords
   - startDate and endDate
   - fields: from config
4. Poll `mcp__xpoz__checkOperationStatus(operation_id)` until complete
5. Get `dataDumpExportOperationId` from the response
6. Poll `mcp__xpoz__checkOperationStatus(dataDumpExportOperationId)` until complete
7. Get `downloadUrl` from the response
8. Download CSV file to `temp/raw_{strategy_name}.csv`
   - **IMPORTANT:** Use `curl -L` (with -L flag) to follow redirects
   - XPOZ download URLs return 302 redirects to S3 signed URLs
   - Without -L flag, you'll download HTML redirect pages instead of CSV data

Repeat for all three strategies.

**Result:** Three CSV files in temp/ folder with all search results.

## Step 3: Score & Filter Leads with Python

Write a Python script that:

1. Loads all three search result CSV files
2. Combines them using pandas concat
3. Deduplicates by username
4. Calculates lead scores (Total: 100 pts):
   - **Intent score (0-50 pts):** How much they're talking about the problem
     - Formula: relevantTweetsCount × 12 (capped at 50)
     - 1 post = 12 pts, 2 = 24 pts, 3 = 36 pts, 4 = 48 pts, 5+ = 50 pts

   - **Recency score (0-40 pts):** How recent = how hot the lead
     - ≤7 days = 40 pts
     - ≤14 days = 30 pts
     - ≤21 days = 20 pts
     - ≤30 days = 10 pts
     - >30 days = 0 pts
     - Note: Extract date from the most recent relevant post in the data

   - **Engagement score (0-10 pts):** Basic quality check (avoid spam/bots)
     - IMPORTANT: Check for division by zero!
     - If relevantTweetsCount > 0 and followersCount > 0:
       - avg_likes = relevantTweetsLikesSum / relevantTweetsCount
       - engagement_rate = (avg_likes / followersCount) × 100
       - engagement_score = min(engagement_rate × 2, 10)
     - Else: engagement_score = 0
5. Sum all scores to get total lead_score
6. Apply filters from config (min_relevant_posts, min_lead_score)
7. Sort by lead_score descending
8. Export top 50 to `temp/scored_leads.csv`

Save and run the Python script.

## Step 4: Get Posts for Top Leads

**IMPORTANT:** Use MCP tools directly - DO NOT write bash scripts for this step.

Load `temp/scored_leads.csv` and for the top 10 leads:

**For each lead:**
1. Call `mcp__xpoz__getTwitterPostsByAuthor` directly with:
   - identifier: username
   - identifierType: "username"
   - startDate: today minus 60 days
   - endDate: today
   - fields: ["id", "text", "createdAtDate", "likeCount", "retweetCount"]
2. Call `mcp__xpoz__checkOperationStatus(operation_id)` to get `dataDumpExportOperationId`
3. Call `mcp__xpoz__checkOperationStatus(dataDumpExportOperationId)` to get `downloadUrl`
4. Use `curl -L` to download CSV to `temp/posts_{username}.csv`

**Execution approach:**
- Start all 10 `getTwitterPostsByAuthor` calls in parallel (they're independent)
- Then poll their statuses
- Then download all CSVs
- This is much faster than sequential processing

**Result:** 10 CSV files with posts from top candidates.

## Step 5: LLM Analysis of Top Leads

**CRITICAL:** This analysis must be based on ACTUAL tweet content, not generic assumptions.

**HOW TO EXECUTE THIS STEP:**
- **DO NOT** write a Python script that calls the Anthropic API (it will fail with authentication errors)
- **INSTEAD:** Perform the analysis directly in this Claude Code session
- You have built-in access to Claude's LLM capabilities - use them directly!

**Process:**
1. Read `config/analysis_prompt.txt` for instructions
2. For each of the top 10 leads:
   a. Use the Read tool to load their posts CSV file (`temp/posts_{username}.csv`)
   b. **Read the actual tweet text** from the "text" column
   c. Analyze the tweets directly (you are the LLM!) to understand:
      - What problems are they experiencing? (be specific!)
      - What solutions are they exploring?
      - What tools/competitors do they mention?
      - What language indicates urgency or readiness to buy?
   d. Score based on tweet content:
      - **Intent (1-10):** Are they researching (3-5), evaluating (6-8), or ready to buy (9-10)?
      - **Urgency (1-10):** How soon do they need a solution? Look for time indicators.
      - **Sentiment:** frustrated (actively complaining) / curious (exploring options) / excited (eager to adopt)
   e. Extract insights:
      - **Pain points:** Quote or paraphrase specific problems from their tweets
      - **Why good lead:** Cite specific evidence from their tweets (not "active user with X posts")
      - **Outreach approach:** Tailor based on their sentiment and stage (don't use generic templates)
3. After analyzing all 10 leads, write the results to `temp/llm_analysis.csv`

**Column naming for LLM analysis:**
- Use `llm_intent_score` (1-10) - NOT to be confused with scoring `intent_score` (0-50 pts)
- Use `llm_urgency_score` (1-10)
- This keeps LLM qualitative scores separate from quantitative scoring metrics

**Quality Check:**
- If a lead's tweets don't relate to workflow automation/AI → mark with low intent (1-3)
- If tweets are too generic → note this in "why_good_lead" field
- Prioritize leads who mention specific tools, processes, or use cases
- **For competitor_frustration leads:** These are already pre-filtered by keywords (pricing complaints, alternatives, frustrations) so prioritize them

**CRITICAL - Content Creator Detection:**
- **IF tweets are mostly:**
  - Lists/threads ("120 AI tools", "10 ways to...")
  - Promotional content ("Follow for more", "RT if you agree")
  - Educational content aimed at followers
  - High frequency posting (multiple posts per day)
  - Heavy use of hashtags and CTAs
- **THEN:** Mark as content creator → intent = 1-2, note "Content creator, not buyer"

**Buyer Signals (prioritize these):**
- Questions about their own workflow ("How do I automate...?")
- Complaints about specific tasks ("Spent 5 hours on manual data entry")
- Seeking help/recommendations for their business
- Low tweet frequency on these topics (1-3 posts = real problem, not content strategy)

**Optional - General Market Insights:**
After analyzing all 10 leads, summarize aggregate patterns:
- Most common pain points across all leads (with frequency counts)
- Overall sentiment distribution (% frustrated/curious/excited)
- Average urgency level and what it means
- Emerging themes, keywords, or competitor mentions
- Keyword recommendations for improving future searches

These insights should be included in the final summary report (Step 7).

## Step 6: Final Export

**CRITICAL:** You MUST create the final output file - this is what the user needs!

Write and RUN a Python script that:

1. Reads `config/output_template.yaml` for column structure
2. Loads `temp/scored_leads.csv` and `temp/llm_analysis.csv`
3. Merges the data on `username` field
4. Maps columns according to template:
   - `intent_score` → from LLM analysis `llm_intent_score` (1-10)
   - `urgency_score` → from LLM analysis `llm_urgency_score` (1-10)
   - `lead_score` → from scored_leads (0-100)
   - Other fields → map as specified in template
5. **IMPORTANT:** Only include columns listed in template (no duplicates!)
6. Sorts by lead_score descending
7. **MUST EXPORT** to `output/leads_{YYYY-MM-DD}.csv` with today's date (e.g., output/leads_2026-01-11.csv)

**After running the script, verify the file exists:**
- Run `ls -lh output/` to confirm the CSV file was created
- If file is missing, re-run the export script

**Common mistakes to avoid:**
- Don't include both `followers` and `followersCount` - use `followers` only
- Don't include both `relevant_posts` and `relevantTweetsCount` - use `relevant_posts` only
- Ensure LLM scores (1-10) don't get confused with scoring metrics (0-50)

## Step 7: Present Summary Report

Create a comprehensive summary report with clear visual formatting:

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📊 WORKFLOW EXECUTION COMPLETE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔍 SEARCH PERFORMANCE
━━━━━━━━━━━━━━━━━━━
- Searches executed: X strategies
- Total users found: XXX
- Unique users: XXX
- Qualified leads (score ≥35): XXX
- Deep analysis completed: Top 10

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🏆 TOP 5 QUALIFIED LEADS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Lead 1: @username (Score: XX.X)
├─ Intent: X/10 | Urgency: X/10 | Sentiment: frustrated/curious/excited
├─ Pain Point: [Specific pain point extracted from their tweets]
├─ Why Good: [Specific insight about their situation]
└─ Approach: [Tailored outreach recommendation]

[Repeat for leads 2-5 with same format]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
💡 MARKET INSIGHTS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Common Pain Points:
• [Most frequently mentioned pain point] (XX leads)
• [Second most common] (XX leads)
• [Third most common] (XX leads)

Sentiment Distribution:
• Frustrated: XX% (XX leads)
• Curious: XX% (XX leads)
• Excited: XX% (XX leads)

Average Urgency: X.X/10
└─ Insight: [What this urgency level means for outreach timing]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🎯 SEARCH OPTIMIZATION SUGGESTIONS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Potential keywords to test:
• [keyword or phrase found in high-quality leads]
• [another recurring theme]
• [competitor mentions or specific tools]

Strategy performance:
• buyer_intent: [X leads found]
• pain_points: [X leads found]
• competitor_frustration: [X leads found]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📁 OUTPUT FILES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

✓ output/leads_YYYY-MM-DD.csv (XX leads ranked by score)

Temp files available:
• temp/scored_leads.csv (all qualified leads before analysis)
• temp/llm_analysis.csv (detailed LLM insights)
• temp/raw_*.csv (original search results)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🚀 NEXT STEPS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Immediate action (next 24h):
→ Direct outreach to top 5 leads with personalized messages
→ Reference their specific pain points in your messaging

This week:
→ Launch targeted campaigns for frustrated segment (XX leads)
→ Educational content series for curious segment (XX leads)

Nurture sequence:
→ Remaining XX leads need longer-term engagement
→ Add to newsletter/content marketing funnel
```

**Important formatting notes:**
- Use actual numbers, not placeholders
- Keep lead descriptions concise (1-2 lines max per field)
- Ensure pain points are specific, not generic
- Base keyword recommendations on actual patterns found in the data

## Important Notes

- Always use 60-day rolling window from today
- Always use CSV export (dataDumpExportOperationId) for all data
- Write all Python code before executing it
- Save intermediate results to temp/ folder
- Explain each phase as you work through it
