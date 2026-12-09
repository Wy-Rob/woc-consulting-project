# WOC Consulting Project: Final Repository

**Course:** IS 3060 | **Team:** Wyatt Robertson, CJ Sorenson, Nick Pickel, Tyler Mason | **Track:** Supply Chain (Track F)

## WOC Problem Statement

WOC's supply chain team tracks vendor purchase orders in a manual spreadsheet. That makes it hard to see which shipments are on time, at risk, or delayed, and hard to judge vendor performance. Data from 700 purchase orders shows vendor delays, defect rates, and stockouts that this process does not surface. WOC needs real-time shipment visibility, evidence-based vendor decisions, and AI-assisted automation with clear governance.

## How This Repository Is Organized

Each folder holds the artifact for that milestone. The labs are listed in the order they were completed, followed by the vibe-coded prototype and the final presentation.

| Folder | Milestone | What it contains |
|---|---|---|
| `lab1-tableau/` | Lab 2: Tableau BI | `Part2_WOC_Dashboard.twbx` (WOC dashboard with three views: average delay days by vendor, defect rate by vendor and product category, purchase orders causing stockouts), `WOC_Dashboard_Screenshot.png` (viewable without Tableau), and the consulting memo `Lab2_Tableau_Memo.pdf`. Key insight: the vendor with the longest average delay (Alpine Gear Co.) also had the lowest defect rate. |
| `lab3-mobile-app/` | Lab 3: Mobile app | `Lab3_Thunkable_Memo.docx`, `THUNKABLE_LINKS.md` (links to the Part 1 employee directory app and the Part 2 supply chain app), and screenshots `WOC_App_Screen1.png` and `WOC_App_Screen2.png`. The Part 2 app is a prototype that replaces the manual spreadsheet with a vendor picker and simulated shipment status. |
| `lab7-web-app/` | Lab 7: Web page and process improvement | Three versions of an HR onboarding page built with ChatGPT (`index_v1.html` as-is, `index_v2.html` improved, `index_v3.html` innovative), `Lab7_Process_Improvement_Evidence.pdf` (screenshots and prompts), and the Word report. |
| `lab8-ai-social-media-assistant/` | Lab 8: AI assistant | `Lab8_AI_Social_Media_Assistant_Evidence.pdf`: a Nike social media assistant with knowledge base, test results, and governance reflection (human review, fact-checking). |
| `lab10-ai-outsourcing/` | Lab 10: AI strategy | `AI_Prototype_and_Outsourcing_Evidence.pdf`: AI business case, Teachable Machine proof of concept, staffing and outsourcing plan ($16,720 estimate), and ethics and governance recommendation. `TEACHABLE_MACHINE_LINK.md` holds the model link. |
| `vibe-coded-prototype/` | Vibe-coded prototype demo | `WOC_PO_8002_Demo.html` is a working purchase order exception review tool. It checks the order data, blocks a supplier draft when fields are missing or don't reconcile, generates a follow-up draft for the vendor, and records buyer sign-off. It uses the historical order PO-8002 (Alpine Gear Co., a 10-day delay linked to a stockout). `WOC_PO_8002_Prompt_Log.md` holds the ChatGPT prompting history used to build it. **Live demo:** https://wy-rob.github.io/woc-consulting-project/vibe-coded-prototype/WOC_PO_8002_Demo.html |
| `final-presentation/` | Final executive presentation | `WOC_Final_Presentation.pdf`: the team's consulting presentation, which draws on the artifacts above. |

## How the Artifacts Support the Final Recommendation

- **Evidence (Lab 2):** dashboard data that quantifies the vendor delay and stockout problem.
- **Solution design (Lab 3, Lab 7):** a vendor visibility prototype and a process-improvement progression from as-is to improved to innovative.
- **AI and automation (Lab 8, Lab 10):** how AI can draft, classify, and automate work, with outsourcing and cost analysis.
- **Governance (Lab 8, Lab 10):** human review, privacy, fairness, and accountability controls.
- **Working prototype (vibe-coded demo):** shows the recommended workflow end to end, from data validation to a supplier follow-up draft to buyer sign-off, with a human approving before anything goes out. It is a classroom prototype: it sends no messages and connects to no live inventory or supplier system.
- **Final presentation:** brings the evidence, prototype, and governance plan together into one recommendation for WOC.
