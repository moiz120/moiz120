# Abdul Moiz Ali

I build tools that help small teams answer enquiries, schedule appointments and keep track of follow-ups. I work with **Python, n8n, FastAPI and React** in Islamabad, Pakistan. I’m available for remote freelance projects.

[Explore Wirefinch](https://wirefinch.pages.dev/#projects) · [LinkedIn](https://www.linkedin.com/in/abdul-moiz-ali-666840142/) · [Email me about a project](mailto:moiz.automations@gmail.com)

## Try a workflow

These interactive examples use fictional records.

| Project | What to try |
| --- | --- |
| [Admissions assistant](https://wirefinch.pages.dev/adviser) | Ask which documents you need, then ask for a guaranteed scholarship. The first question gets a checklist from the course guide. The second goes to an adviser for review. |
| [Salon booking](https://wirefinch-salon.case-7208.chatgpt.site/book) | Pick a service and stylist, then compare available appointment times using fictional customer details. |
| [Salon receptionist](https://wirefinch.pages.dev/reception.html) | Move a booking. The original slot stays reserved until you confirm the change. [See the scheduling code and tests](https://github.com/moiz120/wirefinch-salon). |
| [Property enquiries](https://wirefinch.pages.dev/property.html) | Change a renter’s budget, compare matching homes and prepare a viewing invitation. |

## [AdmitFlow](https://github.com/moiz120/admitflow-n8n) · Student follow-ups

Which students are still waiting for a reply? I built a local dashboard that groups enquiries by topic and shows which follow-ups are due. An adviser can edit a reply, set a reminder or approve a draft for export.

[![AdmitFlow dashboard showing fictional student enquiries, follow-up times and an editable reply](https://raw.githubusercontent.com/moiz120/admitflow-n8n/main/docs/dashboard.png)](https://github.com/moiz120/admitflow-n8n)

Python classifies the enquiries and SQLite stores them. Three n8n workflows handle intake, daily checks and an optional export to Google Sheets and Gmail. The export creates a draft for review. No email goes out automatically.

[Run the local example](https://github.com/moiz120/admitflow-n8n#try-it-with-three-fictional-students) · [Explore the workflows](https://github.com/moiz120/admitflow-n8n/tree/main/workflows)

## [Python and SQL review](https://github.com/moiz120/python-sql-review)

Why does a booking report show 80% when only 40% of leads have an active appointment? This example traces the error to repeated confirmations and a cancellation. It also shows how a model can score 90% accuracy while missing the only urgent enquiry. The project includes English and Urdu explanations and 12 tests using fictional data.

## More projects

- [Code Review Assistant](https://github.com/moiz120/code-review-assistant) combines GitHub webhooks, Python syntax analysis and FAISS search to review pull requests.
- [Multimodal Story Generator](https://github.com/moiz120/multimodal-story-generator) turns a prompt into an illustrated PDF and a narrated video.
- [ResumeAI](https://github.com/moiz120/resume-ai) compares a résumé with a job description and exports an edited PDF.
- [Real-time person tracking](https://github.com/moiz120/realtime-person-tracking) uses YOLOv8 and ByteTrack to follow people across video frames.

I’m studying Artificial Intelligence at Air University, Islamabad. My final-year project is a learning platform for Pakistan’s CSS exam with rubric-based feedback and past-paper analysis.

**Have a workflow in mind?** [Send me a fictional example](mailto:moiz.automations@gmail.com) of what comes in, what your team does next and where it gets stuck.

