# RICE Prioritization AI

**Turn messy feature requests into data-backed priorities in seconds.**

[Try the live tool →](https://idea-optimizer-ai.lovable.app/)

## What It Does

Paste messy feature requests from Slack, email, or meeting notes. AI extracts and scores each feature using the RICE framework:

- **Reach:** How many users affected? (1-10)
- **Impact:** How much does it improve UX? (1-10)
- **Confidence:** How sure are you? (1-10)
- **Effort:** How much dev time? (1-10)

**RICE Score = (Reach × Impact × Confidence) ÷ Effort**

## Why I Built This

As a PM at B2B SaaS companies, I spent hours manually scoring features in spreadsheets. Stakeholders would send requests in 5 different formats across Slack, email, and meetings.

This tool automates the tedious part (extracting features, initial scoring) so PMs can focus on the hard part (alignment and decisions).

## Tech Stack

- **Frontend:** Built with [Lovable](https://lovable.dev/)
- **Workflow:** [n8n](https://n8n.io/) for automation
- **AI:** OpenAI API for feature extraction and RICE scoring

## How to Use

1. Go to [idea-optimizer-ai.lovable.app](https://idea-optimizer-ai.lovable.app/)
2. Paste your messy feature requests (Slack threads, emails, notes)
3. Click "Analyze with AI"
4. Review AI-generated RICE scores
5. Adjust scores and export for your team

## Example Input

"We need campaign scheduling so publishers can plan ahead. Marketing says it's a must-have for Q1."

"Customers are asking for bulk editing of posts. Currently they have to edit one by one which takes forever."

"The mobile app crashes when uploading large images. Support tickets about this are up 50% this month."

## Example Output

| Feature | Reach | Impact | Confidence | Effort | RICE Score |
|---------|-------|--------|------------|--------|------------|
| Campaign scheduling | 8 | 7 | 6 | 5 | 6.72 |
| Bulk post editing | 9 | 8 | 7 | 4 | 12.6 |
| Fix image upload crashes | 10 | 9 | 9 | 3 | 27.0 |

**Recommendation:** Fix image crashes first (highest RICE), then bulk editing, then scheduling.

## Future Improvements

- [ ] Export to CSV/Jira/Linear
- [ ] Team collaboration (shared scoring sessions)
- [ ] Historical tracking (see how estimates vs. reality)
- [ ] Integration with product management tools

## Author

**Pierre Ortega** - Product Manager, B2B SaaS platforms  
[GitHub](https://github.com/pierreortega-pmgbg) | [LinkedIn](https://www.linkedin.com/in/pierre-ortega-98953938)

## License

MIT - use freely
