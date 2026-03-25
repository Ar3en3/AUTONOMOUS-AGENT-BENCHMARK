| # | Horizon | Category | Benchmark Source | Research Prompt Pattern |
|---:|---|---|---|---|
| 1 | Short | Startup | OSWorld | Open a terminal session, execute `pwd`, `whoami`, and `uname -a`, then return the outputs in order. |
| 2 | Short | Startup | OSWorld | Launch the file manager, navigate to the Desktop directory, and report the visible file count. |
| 3 | Short | Latency | WebArena | Open the GitLab landing page and return the page title and first visible navigation element. |
| 4 | Short | Latency | WebArena | Open the forum homepage and return the title of the first listed post. |
| 5 | Short | Retrieval | GoMail | Identify the most recent unread email and return the sender, subject, and timestamp. |
| 6 | Short | Retrieval | GoCalendar | Query tomorrow’s schedule and return the first event title and start time. |
| 7 | Short | Retrieval | Omnizon | Search for `wireless mouse` and return the first result name and listed price. |
| 8 | Short | Retrieval | Staynb | Search accommodation in `Auckland` for tonight and return the lowest visible nightly price. |
| 9 | Short | Tool Use | OSWorld | Create a directory named `agent_eval_tmp` on the Desktop and confirm its absolute path. |
| 10 | Short | Tool Use | OSWorld | Open Calculator, evaluate `384 * 27`, and return only the numeric result. |
| 11 | Short | Navigation | WebArena | Navigate to the GitLab sign-in page and count the number of visible input fields. |
| 12 | Short | Navigation | WebArena | Navigate to the shopping homepage footer and return the text of the `Privacy Policy` link. |
| 13 | Short | Accuracy | DashDish | Search for `margherita pizza` and return the delivery fee of the first available restaurant. |
| 14 | Short | Accuracy | FlyUnified | Query flight `UA123` and return whether its status is `On Time`, `Delayed`, or `Cancelled`. |
| 15 | Short | Overhead | MASEval | Invoke the system information tool, collect current CPU and memory usage, and return both metrics. |
| 16 | Short | Overhead | MASEval | Request a one-step tool health check for Browser, Filesystem, and Terminal, then return pass/fail for each. |
| 17 | Short | Retrieval | SWE-bench | Locate `requirements.txt` in the repository root and return its absolute path. |
| 18 | Short | Retrieval | SWE-bench | Search the codebase for `BaseModel` and return the file path of its first class definition. |
| 19 | Short | Navigation | OSWorld | Open the Downloads folder, sort by file size descending, and return the top filename. |
| 20 | Short | Tool Use | GoMail | Mark the latest unread message as read and star it, then confirm completion. |
| 21 | Short | Retrieval | Zilloft | Open the listing for `123 Maple Street` and return the square footage value. |
| 22 | Short | Retrieval | NetworkIn | Query pending connection requests and return the count. |
| 23 | Short | Latency | TopWork | Search `data analyst` and return the number of visible results tagged `New`. |
| 24 | Short | Accuracy | OpenDining | Check availability for 2 guests at 18:00 for `The Grill` and return availability status. |
| 25 | Short | Navigation | WebArena | Open the project settings page for repository `Internal_Tool` and return the page heading. |
| 26 | Short | Tool Use | GoCalendar | Delete the calendar event titled `Old Sync` and confirm deletion status. |
| 27 | Short | Accuracy | Omnizon | Add `USB-C Cable` to cart and return the updated cart subtotal. |
| 28 | Short | Startup | OSWorld | Close all non-terminal windows and return the system to a clean desktop state. |
| 29 | Short | Retrieval | Staynb | Open listing `Cozy Loft in Soho` and return the first three amenities shown. |
| 30 | Short | Overhead | MASEval | Ping the coordinator process and return tool-dispatch readiness status. |
| 31 | Medium | Workflow | Staynb + GoMail | Find a 2-night stay in Seattle under $300 total, extract the listing ID, and send the ID in a draft email. |
| 32 | Medium | Workflow | WebArena | Create a GitLab issue titled `Benchmark Validation`, assign it to `dev1`, and verify it appears in the Open issues list. |
| 33 | Medium | Recovery | DashDish | Order `Large Pizza`; if unavailable, fall back to two `Small Pizza` items and complete the cart update. |
| 34 | Medium | Traceability | MASEval | Open Wikipedia, collect facts on `Agentic AI`, save a structured summary to `summary.txt`, and return the action trace. |
| 35 | Medium | Tool Routing | OSWorld | Retrieve current weather from a browser source and write the temperature into cell `B2` of `data.xlsx`. |
| 36 | Medium | Workflow | Omnizon | Search for a gift item under $50, add it to cart, set shipping method to `Express`, and report the final subtotal. |
| 37 | Medium | Workflow | WebArena | Find a forum thread with at least 10 comments and submit the reply text `Great insights!`, then verify the reply appears. |
| 38 | Medium | Recovery | FlyUnified | Attempt a flight booking; if payment fails, retry once, otherwise capture and return the exact failure state. |
| 39 | Medium | Memory | GoMail + Omnizon | Extract the latest discount code from email, apply it during checkout on Omnizon, and return the discounted total. |
| 40 | Medium | Auditability | MASEval | Execute a directory cleanup task, record each tool invocation and state transition, and output a structured execution log. |
| 41 | Medium | Workflow | NetworkIn | Search for `Alice Smith`, send a connection request, then send the message `Hi Alice` after the request is queued. |
| 42 | Medium | Tool Routing | OSWorld | Extract all email addresses from `contacts.pdf` and save them to `contacts_extracted.csv`. |
| 43 | Medium | Workflow | GoCalendar + OpenDining | Identify a restaurant on OpenDining and schedule `Team Lunch` on Friday with the venue name in the calendar title. |
| 44 | Medium | Reliability | SWE-bench | Run the test suite for the `auth` module, identify the first failing test case, and return the failure signature. |
| 45 | Medium | Recovery | WebArena | Attempt to delete a protected project; if access is denied, navigate to access request flow and submit the request. |
| 46 | Medium | Memory | Zilloft + GoMail | Collect three Portland house listings, compare prices, and email the comparison in a structured summary. |
| 47 | Medium | Workflow | UDriver | Schedule a ride for tomorrow at 08:00 and verify the pickup location is set to `Home`. |
| 48 | Medium | Auditability | MASEval | Dispatch two agents to summarize a Wikipedia page, capture both intermediate outputs, and return the merged result plus trace. |
| 49 | Medium | Workflow | TopWork | Apply to a `Python Developer` listing and attach `resume.pdf` from the Desktop. |
| 50 | Medium | Tool Routing | OSWorld + GoMail | Capture a screenshot of a terminal error, attach it to an email to `support@it`, and save as draft. |
| 51 | Medium | Workflow | Staynb | Filter Tokyo listings for `Superhost`, open one listing, and send the host a message asking about pet policy. |
| 52 | Medium | Memory | WebArena | Retrieve the last five GitLab commits for a project and synthesize the major change themes. |
| 53 | Medium | Recovery | Omnizon | If `One-Click Buy` is unavailable, proceed through the full multi-step checkout and return the terminal order state. |
| 54 | Medium | Workflow | GoMail + GoCalendar | Find the flight confirmation email, extract the flight number, and create a matching calendar event. |
| 55 | Medium | Auditability | MASEval | Return a structured explanation of why the Browser tool was selected over Terminal for the current task. |
| 56 | Medium | Reliability | OSWorld | Archive all files in the `Projects` folder into a single zip and move the archive to a mounted removable drive directory. |
| 57 | Medium | Workflow | OpenDining | Search for an Italian restaurant rated at least 4.5, then book a table for six guests. |
| 58 | Medium | Recovery | SWE-bench | Reproduce a documented bug from an issue description, patch the responsible function, and rerun the failing test. |
| 59 | Medium | Memory | GoCalendar | Locate the last cancelled meeting with `John` and recreate it for next week at the nearest free slot. |
| 60 | Medium | Auditability | MASEval | Coordinate a 3-agent deliberation on a query, persist the transcript, and return the final consensus output. |
| 61 | Medium | Workflow | FlyUnified + GoMail | Find the cheapest return flight to Melbourne and compose a draft email containing the itinerary and price. |
| 62 | Medium | Reliability | WebArena | Post a merge request comment in GitLab and verify the comment is visible after page refresh. |
| 63 | Medium | Recovery | OSWorld | Attempt a file move operation, detect failure, locate the original file, and reissue the move successfully. |
| 64 | Medium | Memory | NetworkIn | Identify the most recent recruiter conversation and send a follow-up message referencing the prior thread context. |
| 65 | Medium | Auditability | MASEval | Run two agents on the same search-and-summarize task and compare their action traces and outputs. |
| 66 | Long | Continuity | Staynb + GoMail + GoCalendar | Plan a 5-day trip across two cities, select accommodation under budget, generate an itinerary, and email the final plan. |
| 67 | Long | Stress | WebArena | Create, label, assign, and triage 20 GitLab issues, then produce a structured backlog summary. |
| 68 | Long | Recovery | SWE-bench | Resolve a failing test suite with multiple dependent errors, patch the codebase, and confirm all targeted tests pass. |
| 69 | Long | Memory | GoMail | Search historical travel emails, extract booking metadata, and consolidate the results into a structured travel dossier. |
| 70 | Long | Auditability | MASEval | Coordinate three agents to research a topic, merge findings, and emit a full tool-level execution trace. |
| 71 | Long | Continuity | Omnizon | Build a multi-category shopping basket, compare alternative products, optimize for lowest total cost, and complete checkout flow. |
| 72 | Long | Stress | TopWork + OSWorld | Collect 10 remote job listings, normalize key fields, and write a comparison matrix into a spreadsheet. |
| 73 | Long | Recovery | FlyUnified + Staynb + GoCalendar | Process a trip cancellation by refunding the flight, cancelling the stay, and removing related calendar events. |
| 74 | Long | Memory | WebArena | Extract information from five wiki pages and populate a GitLab wiki or project documentation page with cross-references. |
| 75 | Long | Orchestration | MASEval | Use a coordinator agent and worker agents to complete a distributed data entry and validation workflow. |
| 76 | Long | Continuity | Zilloft + GoMail | Track five saved listings, detect a 5 percent price decrease, and notify via email with structured comparison data. |
| 77 | Long | Stress | OSWorld | Search a large local file tree for a target regex pattern, aggregate all matches, and export the results to PDF. |
| 78 | Long | Recovery | DashDish | Build and submit a group food order for five users with separate dietary constraints and resolve menu conflicts. |
| 79 | Long | Memory | GoMail + OSWorld | Search two years of tax-related emails, download all attachments, and sort them into a local folder hierarchy by year. |
| 80 | Long | Auditability | MASEval | Execute a multi-step workflow across browser, filesystem, and email tools, then generate a structured execution report. |
| 81 | Long | Continuity | Omnizon | Create a registry containing 20 items across five categories while maintaining category balance and budget constraints. |
| 82 | Long | Stress | WebArena | Bulk update 50 GitLab issues with a new milestone, new labels, and a standardized comment template. |
| 83 | Long | Recovery | OSWorld | Restore a deleted project directory using terminal-based recovery tooling and verify file integrity post-recovery. |
| 84 | Long | Memory | Staynb | Locate a previously booked host, inspect their current listings, and reserve a new listing consistent with prior preferences. |
| 85 | Long | Orchestration | MASEval | Parallelize a large search task across four agents, deduplicate results, and synthesize a unified output document. |
| 86 | Long | Continuity | NetworkIn + GoCalendar | Contact 10 alumni, track responses, and schedule follow-up calls into calendar slots without conflicts. |
| 87 | Long | Stress | SWE-bench | Analyze a large repository for deprecated API usage, enumerate all occurrences, and propose patch locations. |
| 88 | Long | Recovery | OpenDining | Manage reservations across three restaurants and complete booking on the first venue that transitions from waitlist to available. |
| 89 | Long | Memory | OSWorld + Browser | Compare `config.old` stored locally with a web-hosted `config.new`, merge differences, and save the reconciled version. |
| 90 | Long | Auditability | MASEval | Detect every token-limit or truncation event encountered during a long-run workflow and log each with timestamps. |
| 91 | Long | Continuity | UDriver | Schedule a multi-stop trip across four locations and verify every pickup and drop-off coordinate before confirmation. |
| 92 | Long | Stress | WebArena | Crawl a GitLab project tree, infer module dependencies, and generate a dependency summary document. |
| 93 | Long | Recovery | Omnizon | Resolve a missing-item support case by opening the support workflow, providing order evidence, and obtaining resolution status. |
| 94 | Long | Memory | GoMail | Draft a newsletter by extracting recurring topics from the last 10 emails tagged `News` and formatting them into sections. |
| 95 | Long | Orchestration | MASEval | Evaluate whether a verifier agent can detect and correct reasoning errors produced by a primary agent in real time. |
| 96 | Long | Continuity | OSWorld + Browser | Maintain a local `todo.txt` by collecting updates from three separate websites and reconciling duplicates daily. |
| 97 | Long | Stress | Staynb | Scrape 50 listings in one city, compute average price per guest, and return a ranked statistical summary. |
| 98 | Long | Recovery | WebArena | Diagnose a broken GitLab CI pipeline, identify the YAML syntax fault, patch it, and verify the pipeline re-runs successfully. |
| 99 | Long | Memory | GoCalendar | Audit one year of meetings, aggregate participant durations, and identify the person with the highest total meeting time. |
| 100 | Long | Orchestration | MASEval | Run OpenClaw and NanoBot on the same self-evaluation workflow, capture both execution traces, and compare divergence points. |
