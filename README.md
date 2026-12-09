# Forward Deployed Engineer Roadmap

> A step-by-step roadmap for the forward deployed engineer (FDE) interview, with a lesson for every topic, plus separate tracks for the Anthropic and Google FDE loops. Created by Arslan Ahmad at [DesignGurus.io](https://www.designgurus.io?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme).

[![GitHub stars](https://img.shields.io/github/stars/design-gurus/forward-deployed-engineer-roadmap?style=social)](https://github.com/design-gurus/forward-deployed-engineer-roadmap/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/design-gurus/forward-deployed-engineer-roadmap)](https://github.com/design-gurus/forward-deployed-engineer-roadmap/commits/main)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)

## Table of Contents

- [Who Is a Forward Deployed Engineer?](#who-is-a-forward-deployed-engineer)
- [How the Interview Loop Maps to This Roadmap](#how-the-interview-loop-maps-to-this-roadmap)
- [How to Use This Roadmap](#how-to-use-this-roadmap)
- [Step 0: Start Here](#step-0-start-here)
- [Step 1: What a Forward Deployed Engineer Does](#step-1-what-a-forward-deployed-engineer-does)
- [Step 2: Discovery and Scoping](#step-2-discovery-and-scoping)
- [Step 3: Decomposition Patterns](#step-3-decomposition-patterns)
- [Step 4: Decomposition Problem Bank](#step-4-decomposition-problem-bank)
- [Step 5: The Learning Round](#step-5-the-learning-round)
- [Step 6: The Re-engineering Round](#step-6-the-re-engineering-round)
- [Step 7: Practical Coding](#step-7-practical-coding)
- [Step 8: Applied AI Systems for Customers](#step-8-applied-ai-systems-for-customers)
- [Step 9: The Take-Home Project](#step-9-the-take-home-project)
- [Step 10: Project Deep Dives and Presentations](#step-10-project-deep-dives-and-presentations)
- [Step 11: Behavioral Questions for Customer Work](#step-11-behavioral-questions-for-customer-work)
- [Step 12: Company Loops and Mock Interviews](#step-12-company-loops-and-mock-interviews)
- [Step 13: Final Exam](#step-13-final-exam)
- [Company Track: Anthropic](#company-track-anthropic)
- [Company Track: Google](#company-track-google)
- [Free Reading](#free-reading)
- [FAQ](#faq)

## Who Is a Forward Deployed Engineer?

A forward deployed engineer (FDE) is a software engineer who works with one customer to make a product deliver a measured result on that customer's data, systems, and rules. Most FDE roles today are at AI companies, where the work is to take a model from a demo to a system the customer uses every day.

A product engineer builds a feature for every customer. An FDE makes the product work for one customer, then brings what they learned back to the product team. The job therefore needs three skills:

- **Engineering:** writing production code, building retrieval and agent systems, and connecting them to the customer's APIs and data.
- **Problem finding:** sitting with the customer's staff, finding the real decision behind a vague request, and agreeing on a definition of done.
- **Earning trust:** proving with measurements that the system works, keeping it safe, and explaining trade-offs to engineers and executives.

The FDE interview loop tests all three, which is why it contains rounds that a standard software engineer loop does not have.

## How the Interview Loop Maps to This Roadmap

No company publishes a fixed FDE loop, and each company combines a different set of rounds. The table lists the rounds candidates report most often and the steps that prepare for each one.

| Round | What it tests | Steps |
|---|---|---|
| Decomposition or customer case | Turning a vague customer need into a plan | [Step 2](#step-2-discovery-and-scoping), [Step 3](#step-3-decomposition-patterns), [Step 4](#step-4-decomposition-problem-bank) |
| Learning round | Extending code we have never seen | [Step 5](#step-5-the-learning-round) |
| Re-engineering round | Finding and fixing defects in someone else's code | [Step 6](#step-6-the-re-engineering-round) |
| Practical coding | Messy data, APIs, and SQL | [Step 7](#step-7-practical-coding) |
| Applied AI system design | Designing a system with models, retrieval, and agents | [Step 8](#step-8-applied-ai-systems-for-customers) |
| Take-home project | Scoping, building, and defending a small project | [Step 9](#step-9-the-take-home-project) |
| Project deep dive | Presenting one past project in detail | [Step 10](#step-10-project-deep-dives-and-presentations) |
| Behavioral | Customer conflict, scope, failure, and motivation | [Step 1](#step-1-what-a-forward-deployed-engineer-does), [Step 11](#step-11-behavioral-questions-for-customer-work) |
| Company-specific loop | The full loop at one company | [Step 12](#step-12-company-loops-and-mock-interviews) |

## How to Use This Roadmap

- Follow Steps 0 to 13 in order. Each step is one chapter of [Grokking the Forward Deployed Engineer Interview](https://www.designgurus.io/course/grokking-the-forward-deployed-engineer-interview?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme), which is not tied to any one company.
- Inside each step, read the lessons in the order listed. Each step ends with a short chapter quiz.
- If you are interviewing at Anthropic or Google, finish Steps 0 to 4 first, because every FDE loop includes a customer case. Then move to the matching company track below.
- Lessons marked **(free)** can be read without buying the course.
- After each step, ask yourself: "If an interviewer gave me this round tomorrow, do I know what to do in the first five minutes?" If the answer is yes, move on.

The roadmap has 89 lessons in the main path, 65 in the Anthropic track, and 65 in the Google track, including the chapter quizzes.

## Step 0: Start Here

Read the course introduction first. It maps the chapters to the interview loop and gives study plans for eight, four, and two weeks, so you can pick the one that fits the date of your interview.

- [Course Introduction](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/course-introduction?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme) (free)

## Step 1: What a Forward Deployed Engineer Does

In this step, we learn what the job is and how it differs from a solutions architect or a software engineer role. Every round in the loop tests one part of this job, so this step explains why the loop looks the way it does.

- [What a Forward Deployed Engineer Does](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/what-a-forward-deployed-engineer-does?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme) (free)
- [Forward Deployed Engineers, Solutions Architects, and Software Engineers](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/forward-deployed-engineers-solutions-architects-and-software-engineers?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme) (free)
- [The Customer Engagement Lifecycle](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/the-customer-engagement-lifecycle?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme) (free)
- [How FDE Interview Loops Test the Job](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/how-fde-interview-loops-test-the-job?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme) (free)
- [Chapter quiz](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/chapter-assessment-what-a-forward-deployed-engineer-does?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme) (free): check yourself before the next step

## Step 2: Discovery and Scoping

Discovery is the first conversation with a customer, where we find out who uses the system and what decision it supports. In this step, we learn the questions for the first ten minutes, how to define success with a number, and how to write a one-page scope.

- [Finding the User and the Decision](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/finding-the-user-and-the-decision?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme) (free)
- [Questions for the First Ten Minutes](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/questions-for-the-first-ten-minutes?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme) (free)
- [Mapping the Customer's Data](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/mapping-the-customers-data?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme) (free)
- [Defining Success Before Building](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/defining-success-before-building?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme) (free)
- [The Smallest Version That Delivers Value](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/the-smallest-version-that-delivers-value?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme) (free)
- [Writing a One-Page Scope](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/writing-a-one-page-scope?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme) (free)
- [Chapter quiz](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/chapter-assessment-discovery-and-scoping?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme) (free): check yourself before the next step

## Step 3: Decomposition Patterns

A decomposition round gives us a vague customer need and about 60 minutes to turn it into a plan that a small team could build in weeks. Most customer problems fall into a few repeating shapes, and this step teaches eight of them, from a human review queue to a forecasting tool.

- [What Decomposition Means](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/what-decomposition-means?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Automating a Human Review Queue](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/automating-a-human-review-queue?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Syncing Two Systems of Record](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/syncing-two-systems-of-record?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [A Data Pipeline With a Decision Screen](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/a-data-pipeline-with-a-decision-screen?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [An Assistant Over Documents](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/an-assistant-over-documents?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Monitoring Events and Raising Alerts](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/monitoring-events-and-raising-alerts?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Sharing Data Without Exposing Records](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/sharing-data-without-exposing-records?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Forecasting and Planning Tools](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/forecasting-and-planning-tools?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Combining Patterns in One Design](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/combining-patterns-in-one-design?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Chapter quiz](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/chapter-assessment-decomposition-patterns?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): check yourself before the next step

## Step 4: Decomposition Problem Bank

In this step, we practice decomposition on twelve customer problems from different industries. Try each problem on paper for 30 minutes before reading the worked answer.

- [How to Use the Problem Bank](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/how-to-use-the-problem-bank?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Reducing Hospital Billing Errors](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/reducing-hospital-billing-errors?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Improving Traffic at City Intersections](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/improving-traffic-at-city-intersections?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Preventing Warehouse Stockouts](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/preventing-warehouse-stockouts?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Syncing Two Employee Record Systems](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/syncing-two-employee-record-systems?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [A Field Inspection App for Bridges](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/a-field-inspection-app-for-bridges?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [A Shared Research Dataset for Several Teams](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/a-shared-research-dataset-for-several-teams?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Deflecting Support Tickets With an Assistant](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/deflecting-support-tickets-with-an-assistant?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Reviewing Supplier Contracts](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/reviewing-supplier-contracts?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Scheduling Fleet Maintenance](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/scheduling-fleet-maintenance?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Planning School Bus Routes](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/planning-school-bus-routes?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Alerting on Unusual Energy Usage](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/alerting-on-unusual-energy-usage?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Reviewing Grant Applications](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/reviewing-grant-applications?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Chapter quiz](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/chapter-assessment-decomposition-problem-bank?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): check yourself before the next step

## Step 5: The Learning Round

In a learning round, the interviewer hands us code we have never seen and asks us to extend it. This step gives a reading order for an unfamiliar codebase, then four exercises that each add one feature to the same small service.

- [Reading an Unfamiliar Codebase](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/reading-an-unfamiliar-codebase?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Asking Good Questions About Code You Did Not Write](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/asking-good-questions-about-code-you-did-not-write?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Exercise: Adding a Field to the Claims Service](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/exercise-adding-a-field-to-the-claims-service?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Exercise: Adding a New Routing Rule](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/exercise-adding-a-new-routing-rule?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Exercise: Adding a Retry to an External Call](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/exercise-adding-a-retry-to-an-external-call?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Exercise: Adding a Daily Summary Report](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/exercise-adding-a-daily-summary-report?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Chapter quiz](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/chapter-assessment-the-learning-round?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): check yourself before the next step

## Step 6: The Re-engineering Round

In a re-engineering round, we find and fix defects in code someone else wrote. This step gives a debugging method, then four exercises with one real defect each: wrong routing, double counting, lost updates, and time zones.

- [A Method for Debugging Unfamiliar Code](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/a-method-for-debugging-unfamiliar-code?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Exercise: Claims Routed to the Wrong Queue](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/exercise-claims-routed-to-the-wrong-queue?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Exercise: A Report That Counts Some Claims Twice](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/exercise-a-report-that-counts-some-claims-twice?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Exercise: A Sync Job That Loses Updates](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/exercise-a-sync-job-that-loses-updates?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Exercise: Dates That Break Across Time Zones](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/exercise-dates-that-break-across-time-zones?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Chapter quiz](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/chapter-assessment-the-reengineering-round?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): check yourself before the next step

## Step 7: Practical Coding

FDE coding rounds use messy data, external APIs, and SQL more often than puzzle problems. In this step, we practice the kind of code a customer engagement needs, including code that has to change as each new requirement arrives.

- [What Practical Coding Questions Test](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/what-practical-coding-questions-test?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Cleaning and Joining Messy Data](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/cleaning-and-joining-messy-data?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Calling and Wrapping an External API](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/calling-and-wrapping-an-external-api?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [SQL for Customer Data](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/sql-for-customer-data?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Code That Grows With Each Requirement](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/code-that-grows-with-each-requirement?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Chapter quiz](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/chapter-assessment-practical-coding?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): check yourself before the next step

## Step 8: Applied AI Systems for Customers

Most FDE design rounds now include a model. In this step, we learn when to use rules, a model, or a person, and then how to add retrieval, agents, evaluation, guardrails, cost limits, and compliance for a regulated customer.

- [Choosing Between Rules, Models, and People](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/choosing-between-rules-models-and-people?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Retrieval Over Customer Documents](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/retrieval-over-customer-documents?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Tools and Agents Inside Customer Systems](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/tools-and-agents-inside-customer-systems?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Measuring Whether the System Works](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/measuring-whether-the-system-works?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Guardrails and Human Review](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/guardrails-and-human-review?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Cost and Latency at Customer Scale](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/cost-and-latency-at-customer-scale?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Security and Compliance for Regulated Customers](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/security-and-compliance-for-regulated-customers?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Chapter quiz](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/chapter-assessment-applied-ai-systems-for-customers?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): check yourself before the next step

## Step 9: The Take-Home Project

Some companies send a take-home project and then review it with us live. In this step, we learn how to scope it, build it in stages, write it up for a customer, and defend each decision in the review.

- [Scoping a Take-Home Project](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/scoping-a-take-home-project?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Building It in Stages](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/building-it-in-stages?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Writing It Up for a Customer](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/writing-it-up-for-a-customer?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Defending It in a Live Review](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/defending-it-in-a-live-review?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Chapter quiz](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/chapter-assessment-the-take-home-project?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): check yourself before the next step

## Step 10: Project Deep Dives and Presentations

In a project deep dive, we present one past project and answer detailed questions about it. This step covers how to choose the project, how to open with the result, and how to present the same work to executives.

- [Choosing the Project to Present](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/choosing-the-project-to-present?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Opening With Impact](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/opening-with-impact?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Answering Follow-Up Questions](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/answering-follow-up-questions?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Presenting to Executives](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/presenting-to-executives?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Chapter quiz](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/chapter-assessment-project-deep-dives-and-presentations?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): check yourself before the next step

## Step 11: Behavioral Questions for Customer Work

FDE behavioral questions focus on customers: difficult stakeholders, scope pressure, production failures, and feedback to the product team. This step gives a prepared story for each.

- [Why Forward Deployed Engineering](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/why-forward-deployed-engineering?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Difficult Customers and Stakeholders](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/difficult-customers-and-stakeholders?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Pushing Back on Scope and Deadlines](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/pushing-back-on-scope-and-deadlines?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Owning a Failure in Production](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/owning-a-failure-in-production?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Carrying Customer Feedback to the Product Team](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/carrying-customer-feedback-to-the-product-team?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Chapter quiz](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/chapter-assessment-behavioral-questions-for-customer-work?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): check yourself before the next step

## Step 12: Company Loops and Mock Interviews

Each company runs a different loop. In this step, we read the reported loops at Palantir, OpenAI, Anthropic, and AI startups, then work through three full mock loops with grading notes.

- [The Palantir Loop](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/the-palantir-loop?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [The OpenAI Loop](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/the-openai-loop?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [The Anthropic Loop](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/the-anthropic-loop?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Cognition and Other AI Startups](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/cognition-and-other-ai-startups?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Mock Loop One: Palantir-Style Onsite](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/mock-loop-one-palantir-style-onsite?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Mock Loop Two: AI Lab Loop](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/mock-loop-two-ai-lab-loop?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Mock Loop Three: Startup Customer Loop](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/mock-loop-three-startup-customer-loop?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Chapter quiz](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/chapter-assessment-company-loops-and-mock-interviews?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): check yourself before the next step

## Step 13: Final Exam

Take the final exam when every step above is done. Go back to the matching step for every question you miss.

- [Final exam](https://www.designgurus.io/course-play/grokking-the-forward-deployed-engineer-interview/doc/final-exam?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): questions drawn from every chapter

## Company Track: Anthropic

This track covers what is specific to the Anthropic FDE loop: the Claude platform, evaluation, the technical use case screen, staged coding, and the values round. It does not repeat the discovery, decomposition, and general applied AI material from the main path, so finish Steps 0 to 4 first and read Step 8 when you reach solution design.

Course: [Grokking the Anthropic Forward Deployed Engineer Interview](https://www.designgurus.io/course/grokking-the-anthropic-forward-deployed-engineer-interview?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)

### Anthropic 0: Start Here

Start with the course introduction. It explains how this course builds on the general roadmap above.

- [Course Introduction](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/course-introduction?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme) (free)

### Anthropic 1: The Forward Deployed Engineer Role at Anthropic

What an Anthropic FDE builds with customers, and how the role differs from other applied AI roles there.

- [What a Forward Deployed Engineer Does at Anthropic](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/what-a-forward-deployed-engineer-does-at-anthropic?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme) (free)
- [Forward Deployed Engineers and Other Applied AI Roles](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/forward-deployed-engineers-and-other-applied-ai-roles?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme) (free)
- [What an Anthropic FDE Ships](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/what-an-anthropic-fde-ships?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme) (free)
- [How the Mission Shows Up in Customer Work](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/how-the-mission-shows-up-in-customer-work?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme) (free)
- [Chapter quiz](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/chapter-assessment-the-fde-role-at-anthropic?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): check yourself before the next step

### Anthropic 2: The Loop and Its Rules

The two loop shapes candidates report, Anthropic's published rules on AI use in interviews, and the timeline.

- [The Two Reported Loop Shapes](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/the-two-reported-loop-shapes?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme) (free)
- [Anthropic's Rules on AI Use in Interviews](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/anthropics-rules-on-ai-use-in-interviews?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme) (free)
- [References, Timeline, and Preparing for an Uncertain Loop](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/references-timeline-and-preparing-for-an-uncertain-loop?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme) (free)
- [Chapter quiz](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/chapter-assessment-the-loop-and-its-rules?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): check yourself before the next step

### Anthropic 3: The Claude Platform for Forward Deployed Engineers

The Claude platform features an Anthropic FDE uses with customers: the Messages API, tool use, prompt caching, MCP servers, the Agent SDK, and Agent Skills.

- [The Messages API and Tool Use](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/the-messages-api-and-tool-use?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Prompt Engineering for Customer Workflows](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/prompt-engineering-for-customer-workflows?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Context Windows and Long Documents](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/context-windows-and-long-documents?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Prompt Caching, Batch Processing, and Cost](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/prompt-caching-batch-processing-and-cost?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Extended Thinking and Effort](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/extended-thinking-and-effort?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Building MCP Servers](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/building-mcp-servers?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Agents and the Claude Agent SDK](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/agents-and-the-claude-agent-sdk?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Agent Skills in Practice](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/agent-skills-in-practice?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Choosing a Model and a Deployment Platform](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/choosing-a-model-and-a-deployment-platform?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Chapter quiz](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/chapter-assessment-the-claude-platform?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): check yourself before the next step

### Anthropic 4: Evals First

An evaluation set is a fixed list of inputs with expected results, used to measure a model's quality before and after each change. This chapter shows how to build one from customer data and grade it.

- [Why Evaluation Comes Before Building](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/why-evaluation-comes-before-building?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Building an Evaluation Set From Customer Data](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/building-an-evaluation-set-from-customer-data?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Grading With Code, People, and Model Graders](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/grading-with-code-people-and-model-graders?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Regression Testing and Red Teaming a Deployment](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/regression-testing-and-red-teaming-a-deployment?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Chapter quiz](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/chapter-assessment-evals-first?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): check yourself before the next step

### Anthropic 5: The Technical Use Case Screen

How the use case screen works, with a worked example that reclassifies ten thousand support tickets.

- [What the Use Case Screen Tests](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/what-the-use-case-screen-tests?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Planning a Long-Running Task With MCP](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/planning-a-long-running-task-with-mcp?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Worked Example: Reclassifying Ten Thousand Support Tickets](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/worked-example-reclassifying-ten-thousand-support-tickets?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Chapter quiz](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/chapter-assessment-the-technical-use-case-screen?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): check yourself before the next step

### Anthropic 6: The Staged Coding Round

In a staged coding round, the requirements grow after each part is solved. This chapter has six runnable exercises in that format.

- [How Staged Coding Rounds Work](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/how-staged-coding-rounds-work?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Exercise: An LRU Cache That Gains Constraints](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/exercise-an-lru-cache-that-gains-constraints?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Exercise: Turning Stack Samples Into Execution Traces](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/exercise-turning-stack-samples-into-execution-traces?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Exercise: Finding Duplicate Files](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/exercise-finding-duplicate-files?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Exercise: A Token Budget Allocator](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/exercise-a-token-budget-allocator?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Exercise: A Tool Call Orchestrator](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/exercise-a-tool-call-orchestrator?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Exercise: A Rate Limiter for Model Requests](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/exercise-a-rate-limiter-for-model-requests?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Common Mistakes in Staged Rounds](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/common-mistakes-in-staged-rounds?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Chapter quiz](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/chapter-assessment-the-staged-coding-round?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): check yourself before the next step

### Anthropic 7: The Customer Conversation

Discovery without jargon, explaining model limits, answering a security reviewer, and three practice conversations.

- [Discovery Without Jargon](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/discovery-without-jargon?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Explaining What Claude Can and Cannot Do](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/explaining-what-claude-can-and-cannot-do?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Answering a Security Reviewer](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/answering-a-security-reviewer?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Saying No and Offering a Smaller Version](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/saying-no-and-offering-a-smaller-version?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Three Practice Conversations](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/three-practice-conversations?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Chapter quiz](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/chapter-assessment-the-customer-conversation?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): check yourself before the next step

### Anthropic 8: Solution Design for Claude Deployments

A design method for Claude deployments, applied to retrieval, an agent that acts in customer systems, and a high-volume pipeline.

- [A Method for Claude Solution Design](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/a-method-for-claude-solution-design?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Designing Retrieval Over Customer Documents](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/designing-retrieval-over-customer-documents?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Designing an Agent That Acts in Customer Systems](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/designing-an-agent-that-acts-in-customer-systems?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Designing a High-Volume Model Pipeline](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/designing-a-high-volume-model-pipeline?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Security and Data Handling for Regulated Customers](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/security-and-data-handling-for-regulated-customers?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Naming Failure Modes Before You Are Asked](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/naming-failure-modes-before-you-are-asked?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Chapter quiz](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/chapter-assessment-solution-design?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): check yourself before the next step

### Anthropic 9: The Hiring Manager Deep Dive

How to prepare one project for the hiring manager, including why you used a model at all.

- [Choosing and Preparing One Project](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/choosing-and-preparing-one-project?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Answering Why You Used a Model](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/answering-why-you-used-a-model?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Chapter quiz](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/chapter-assessment-the-hiring-manager-deep-dive?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): check yourself before the next step

### Anthropic 10: The Values Round

Anthropic's published positions on AI safety, and how to form and explain your own view, including where you disagree.

- [Anthropic's Published Positions on AI Safety](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/anthropics-published-positions-on-ai-safety?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Forming Your Own View, Including Disagreement](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/forming-your-own-view-including-disagreement?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Values Questions About Customer Work](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/values-questions-about-customer-work?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Values Questions About Your Own Conduct](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/values-questions-about-your-own-conduct?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Why Anthropic: Answers That Are Not Generic](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/why-anthropic-answers-that-are-not-generic?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Chapter quiz](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/chapter-assessment-the-values-round?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): check yourself before the next step

### Anthropic 11: Mock Loops and a Study Plan

Two full mock loops and a thirty-day study plan.

- [Mock Loop One: The Use Case Screen Shape](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/mock-loop-one-the-use-case-screen-shape?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Mock Loop Two: The Customer Roleplay Shape](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/mock-loop-two-the-customer-roleplay-shape?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [A Thirty-Day Study Plan](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/a-thirty-day-study-plan?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Chapter quiz](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/chapter-assessment-mock-loops-and-a-study-plan?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): check yourself before the next step

### Anthropic 12: Final Exam

Questions drawn from every chapter of the Anthropic track.

- [Final exam](https://www.designgurus.io/course-play/grokking-the-anthropic-forward-deployed-engineer-interview/doc/final-exam?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): questions drawn from every chapter

## Company Track: Google

This track covers what is specific to the Google Cloud FDE loop: the teams that hire FDEs, the hiring committee, the Google AI stack, the algorithm round, the "vibe coding" round, and agentic system design. Finish Steps 0 to 4 of the main path first.

Course: [Grokking the Google Forward Deployed Engineer Interview](https://www.designgurus.io/course/grokking-the-google-forward-deployed-engineer-interview?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)

### Google 0: Start Here

Start with the course introduction. It explains how this course builds on the general roadmap above.

- [Introduction](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/introduction?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme) (free)

### Google 1: The Forward Deployed Engineer Role at Google Cloud

What a Google Cloud FDE does, the teams that hire FDEs and what each one ships, and the levels from FDE I to Staff.

- [What a Forward Deployed Engineer Does at Google Cloud](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/what-a-forward-deployed-engineer-does-at-google-cloud?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme) (free)
- [The FDE Teams and What Each One Ships](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/the-fde-teams-and-what-each-one-ships?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme) (free)
- [Forward Deployed Engineers, Customer Engineers, and Other Google Cloud Roles](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/forward-deployed-engineers-customer-engineers-and-other-google-cloud-roles?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme) (free)
- [Levels from FDE I to Staff](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/levels-from-fde-i-to-staff?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme) (free)
- [Chapter quiz](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/chapter-assessment-the-fde-role-at-google-cloud?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme) (free): check yourself before the next step

### Google 2: How Google Decides

The loop round by round, the hiring committee and the written packet it reads, team match, and the rules for AI tools.

- [The Google FDE Loop, Round by Round](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/the-google-fde-loop-round-by-round?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme) (free)
- [The Hiring Committee and Your Written Packet](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/the-hiring-committee-and-your-written-packet?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme) (free)
- [Team Match, Timelines, and Bilingual Roles](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/team-match-timelines-and-bilingual-roles?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme) (free)
- [Rules for AI Tools and Shared Documents](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/rules-for-ai-tools-and-shared-documents?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme) (free)
- [Chapter quiz](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/chapter-assessment-how-google-decides?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme) (free): check yourself before the next step

### Google 3: The Google AI Stack for Forward Deployed Engineers

Gemini, Vertex AI, the Agent Development Kit, MCP and A2A, grounding, evaluation, and security perimeters.

- [Gemini Models and the Gemini API](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/gemini-models-and-the-gemini-api?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Long Context, Context Caching, and Cost per Request](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/long-context-context-caching-and-cost-per-request?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Vertex AI and Google's Agent Platform](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/vertex-ai-and-googles-agent-platform?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Building Agents with the Agent Development Kit](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/building-agents-with-the-agent-development-kit?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [MCP, A2A, and OAuth for Agent Tools](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/mcp-a2a-and-oauth-for-agent-tools?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Grounding and Enterprise Retrieval](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/grounding-and-enterprise-retrieval?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Evaluation, Tracing, and LLM-Native Metrics](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/evaluation-tracing-and-llmnative-metrics?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Security Perimeters, Identity, and Sensitive Data](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/security-perimeters-identity-and-sensitive-data?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Chapter quiz](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/chapter-assessment-the-google-ai-stack?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): check yourself before the next step

### Google 4: The Data Cloud Track

For Data Cloud roles: BigQuery and Spark, measured workload migrations, and de-identifying sensitive data for a proof of concept.

- [What a Data Cloud Forward Deployed Engineer Builds](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/what-a-data-cloud-forward-deployed-engineer-builds?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [BigQuery and Spark for Forward Deployed Engineers](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/bigquery-and-spark-for-forward-deployed-engineers?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Migrating a Workload with Measured Price-Performance](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/migrating-a-workload-with-measured-priceperformance?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [A Data Foundation Agents Can Trust](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/a-data-foundation-agents-can-trust?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [De-identifying Sensitive Data for a Proof of Concept](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/deidentifying-sensitive-data-for-a-proof-of-concept?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Chapter quiz](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/chapter-assessment-the-data-cloud-track?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): check yourself before the next step

### Google 5: The DSA Coding Round

The algorithm topics reported most often for this round, practiced under time pressure.

- [How Google Runs the Coding Round](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/how-google-runs-the-coding-round?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Intervals and Sweep Line](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/intervals-and-sweep-line?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Prefix Sums and 2D Dynamic Programming](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/prefix-sums-and-2d-dynamic-programming?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Graphs and Search Under Time Pressure](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/graphs-and-search-under-time-pressure?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Changing Approach in the Middle of a Question](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/changing-approach-in-the-middle-of-a-question?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Chapter quiz](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/chapter-assessment-the-dsa-coding-round?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): check yourself before the next step

### Google 6: The Vibe Coding Round

In a "vibe coding" round, we build a small working tool from a loose specification that changes during the hour. This chapter has a plan for the hour and four exercises.

- [What the Vibe Coding Round Tests](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/what-the-vibe-coding-round-tests?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [A Plan for the Hour](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/a-plan-for-the-hour?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Exercise: Reconcile a Messy Shipment Export](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/exercise-reconcile-a-messy-shipment-export?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Exercise: Handle a Burst of Records](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/exercise-handle-a-burst-of-records?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Exercise: Extend Code You Did Not Write](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/exercise-extend-code-you-did-not-write?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Exercise: Build a Small Tool from a Loose Specification](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/exercise-build-a-small-tool-from-a-loose-specification?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Working with an AI Assistant When It Is Allowed](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/working-with-an-ai-assistant-when-it-is-allowed?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Chapter quiz](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/chapter-assessment-the-vibe-coding-round?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): check yourself before the next step

### Google 7: Agentic and ML System Design

A framework for the design round, agent loops and step budgets, safety, scaling, and five worked designs.

- [A Framework for the Google FDE Design Round](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/a-framework-for-the-google-fde-design-round?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Agent Loops, Step Budgets, and Stuck Agents](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/agent-loops-step-budgets-and-stuck-agents?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Safety: Permissions, Human Approval, and Input Checks](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/safety-permissions-human-approval-and-input-checks?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Scaling Agents: Concurrency, Quotas, and Cost](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/scaling-agents-concurrency-quotas-and-cost?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Worked Design: Retrieval over a Customer's Private Documents](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/worked-design-retrieval-over-a-customers-private-documents?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Worked Design: A Support Agent for Shippers](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/worked-design-a-support-agent-for-shippers?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Worked Design: A Billing Data Agent with Governance](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/worked-design-a-billing-data-agent-with-governance?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Worked Design: A Spec-to-Pull-Request Pipeline](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/worked-design-a-spectopullrequest-pipeline?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Worked Design: A Multi-Agent Exceptions Workflow](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/worked-design-a-multiagent-exceptions-workflow?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Chapter quiz](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/chapter-assessment-agentic-and-ml-system-design?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): check yourself before the next step

### Google 8: The Customer Conversation

Discovery with a Google Cloud customer, a role-play with the interviewer as the customer's CTO, and trade-offs for executives.

- [Discovery with a Google Cloud Customer](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/discovery-with-a-google-cloud-customer?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Role-Play: The Interviewer as the Customer's CTO](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/roleplay-the-interviewer-as-the-customers-cto?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Explaining Trade-offs to Executives](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/explaining-tradeoffs-to-executives?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Chapter quiz](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/chapter-assessment-the-customer-conversation?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): check yourself before the next step

### Google 9: Googleyness and Leadership

What Googleyness means for a customer-facing role, and a story bank for ambiguity, failure, and disagreement.

- [What Googleyness Means for a Forward Deployed Engineer](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/what-googleyness-means-for-a-forward-deployed-engineer?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Building a Story Bank for a Customer-Facing Role](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/building-a-story-bank-for-a-customerfacing-role?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Ambiguity, Failure, and Disagreement with a Customer](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/ambiguity-failure-and-disagreement-with-a-customer?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Why Google Cloud, and Why This Team](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/why-google-cloud-and-why-this-team?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Chapter quiz](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/chapter-assessment-googleyness-and-leadership?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): check yourself before the next step

### Google 10: Mock Loops and a Study Plan

Three mock loops at different levels and a six-week study plan.

- [Mock Loop: GenAI FDE III](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/mock-loop-genai-fde-iii?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Mock Loop: Data Cloud FDE IV](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/mock-loop-data-cloud-fde-iv?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Mock Loop: Staff FDE](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/mock-loop-staff-fde?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [A Six-Week Study Plan](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/a-sixweek-study-plan?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme)
- [Chapter quiz](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/chapter-assessment-mock-loops-and-a-study-plan?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): check yourself before the next step

### Google 11: Final Exam

Questions drawn from every chapter of the Google track.

- [Final exam](https://www.designgurus.io/course-play/grokking-the-google-forward-deployed-engineer-interview/doc/final-exam?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): questions drawn from every chapter

## Free Reading

These free pages on DesignGurus.io answer the most common questions about the FDE loop.

- [What is the forward deployed engineer interview process like, round by round?](https://www.designgurus.io/answers/detail/what-is-the-forward-deployed-engineer-interview-process-like-round-by-round?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): the whole loop on one page.
- [Forward deployed engineer vs. solutions architect vs. software engineer](https://www.designgurus.io/answers/detail/forward-deployed-engineer-vs-solutions-architect-vs-software-engineer-what-is-the-difference?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): how the three roles and their interviews differ.
- [What is the Palantir decomposition interview?](https://www.designgurus.io/answers/detail/what-is-the-palantir-decomposition-interview-how-the-fde-round-works?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): how the best-known FDE round works.
- [What is the OpenAI forward deployed engineer interview like, round by round?](https://www.designgurus.io/answers/detail/what-is-the-openai-forward-deployed-engineer-interview-like-round-by-round?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): the OpenAI loop.
- [What is the Anthropic forward deployed engineer interview like, round by round?](https://www.designgurus.io/answers/detail/what-is-the-anthropic-forward-deployed-engineer-interview-like-round-by-round?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): the Anthropic loop.
- [What is the Google FDE vibe coding round?](https://www.designgurus.io/answers/detail/what-is-the-google-fde-vibe-coding-round-how-it-works-and-how-to-prepare?utm_source=github&utm_medium=repo&utm_campaign=forward-deployed-engineer-roadmap&utm_content=readme): how the round works and how to prepare.

For a short explanation of each round and each company's loop, see the companion repository [forward-deployed-engineer-interview](https://github.com/design-gurus/forward-deployed-engineer-interview). For the system design round, see [Grokking AI System Design](https://github.com/design-gurus/grokking-ai-system-design) and [Grokking System Design](https://github.com/design-gurus/grokking-system-design).

## FAQ

### How do I become a forward deployed engineer?

Most FDEs start as software engineers who have also worked directly with users or customers. To get hired, prepare for the rounds that are specific to the role, mainly the customer case and practical coding, and have one past project ready to present in detail. Steps 1 to 4 of this roadmap cover the customer side of the role.

### Do I need a machine learning background?

No. FDE roles at AI companies expect us to build with models, not to train them. We need to know retrieval, tool use, agents, evaluation, and cost at the level that Step 8 teaches.

### How long does this roadmap take?

The course introduction gives three plans for the main path: eight weeks at about five hours a week, four weeks at nine to ten hours a week, or two weeks at about eighteen hours a week. The Anthropic track ends with its own thirty-day plan and the Google track with a six-week plan, so start a company track early if your interview date is fixed.

### Which company track should I take?

Take the track for the company you are interviewing with. For Palantir, OpenAI, and AI startups, the main path covers the loop, and Step 12 describes each company's reported rounds.

## More free guides

Every guide below is free, follows the same short-page format, and comes from DesignGurus.io.

- **Core guides:** [Grokking System Design](https://github.com/design-gurus/grokking-system-design), [Grokking Coding Interview](https://github.com/design-gurus/grokking-coding-interview), [Grokking AI System Design](https://github.com/design-gurus/grokking-ai-system-design), [Design Patterns](https://github.com/design-gurus/design-patterns), [Best System Design Resources](https://github.com/design-gurus/best-system-design-resources), [Best System Design Courses](https://github.com/design-gurus/best-system-design-courses)
- **By interview round:** [System Design Numbers](https://github.com/design-gurus/system-design-numbers), [API Design Interview](https://github.com/design-gurus/api-design-interview), [Frontend System Design Interview](https://github.com/design-gurus/frontend-system-design-interview), [Mobile System Design Interview](https://github.com/design-gurus/mobile-system-design-interview), [Microservices Interview Questions](https://github.com/design-gurus/microservices-interview-questions), [Concurrency Interview](https://github.com/design-gurus/concurrency-interview)
- **By role:** [DevOps and SRE Interview](https://github.com/design-gurus/devops-sre-interview), [Data Engineering Interview](https://github.com/design-gurus/data-engineering-interview), [Forward Deployed Engineer Interview](https://github.com/design-gurus/forward-deployed-engineer-interview), [Solutions Architect Interview](https://github.com/design-gurus/solutions-architect-interview)
- **Seniority and behavioral:** [Staff Engineer Interview](https://github.com/design-gurus/staff-engineer-interview), [Engineering Manager Interview](https://github.com/design-gurus/engineering-manager-interview), [Amazon Leadership Principles](https://github.com/design-gurus/amazon-leadership-principles), [Software Engineer Levels](https://github.com/design-gurus/software-engineer-levels)
- **By company:** [Google Interview Guide](https://github.com/design-gurus/google-interview-guide), [Meta Interview Guide](https://github.com/design-gurus/meta-interview-guide), [Amazon Interview Guide](https://github.com/design-gurus/amazon-interview-guide), [Microsoft Interview Guide](https://github.com/design-gurus/microsoft-interview-guide), [Apple Interview Guide](https://github.com/design-gurus/apple-interview-guide), [Netflix Interview Guide](https://github.com/design-gurus/netflix-interview-guide), [OpenAI Interview Guide](https://github.com/design-gurus/openai-interview-guide), [Anthropic Interview Guide](https://github.com/design-gurus/anthropic-interview-guide)

## License

The content of this repository is licensed under [CC BY 4.0](LICENSE). The linked lessons belong to DesignGurus.io. This roadmap is independent and is not affiliated with any company it names.
