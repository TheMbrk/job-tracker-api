# Job Tracker API

A Laravel REST API for tracking job applications and checking how well a resume matches a job
description. It uses IBM Watson Natural Language Understanding (NLU) to pull keywords out of job
descriptions and resumes, and stores everything in PostgreSQL on Supabase.

**Status:** built in June 2026. The hosted demo is offline (the Watson NLU free tier ended), but
the full code is here and runs locally with your own Watson and Postgres credentials.

## What it does

- **Track applications** through a status pipeline: `saved` → `applied` → `interview` → `offer` / `rejected`.
- **Analyze job descriptions.** When you save a job, the API sends the description to Watson NLU
  and stores the top 20 keywords, categories and sentiment with the record.
- **Match a resume to a job.** Upload a PDF resume and paste a job description. The API extracts
  the resume text, runs both through Watson NLU, and returns a 0–100% match score with matched
  skills, missing skills and a short recommendation.

## Stack

| Layer | Tech |
|---|---|
| Framework | Laravel 13 (PHP 8.4) |
| Database | PostgreSQL on Supabase |
| NLP | IBM Watson Natural Language Understanding |
| PDF parsing | `smalot/pdfparser` |
| HTTP client | Guzzle |

## Endpoints

| Method | Path | What it does |
|---|---|---|
| `GET` | `/api/job-applications` | List all applications, newest first |
| `POST` | `/api/job-applications` | Create one; analyzes the job description with Watson NLU |
| `GET` | `/api/job-applications/{id}` | Get one application |
| `PUT` | `/api/job-applications/{id}` | Update status, company or position |
| `DELETE` | `/api/job-applications/{id}` | Delete one application |
| `POST` | `/api/resume-match` | Upload a PDF resume + job description, get a match score |

### Example: create an application

```bash
curl -X POST http://localhost:8000/api/job-applications \
  -H "Content-Type: application/json" \
  -d '{
    "company_name": "Acme",
    "position": "Backend Developer",
    "job_description": "We need a Laravel developer with REST API, PostgreSQL and Docker experience...",
    "job_url": "https://example.com/jobs/123"
  }'
```

### Example: resume match

```bash
curl -X POST http://localhost:8000/api/resume-match \
  -F "resume=@resume.pdf" \
  -F "job_description=We need a Laravel developer with REST API, PostgreSQL and Docker experience..."
```

Response shape:

```json
{
  "match_score": 67,
  "matched_skills": ["laravel", "rest api"],
  "missing_skills": ["docker"],
  "resume_skills": ["..."],
  "job_skills": ["..."],
  "recommendation": "Good match. Tailor your resume to highlight missing skills."
}
```

Rules: the resume must be a PDF up to 2 MB, and the job description at least 50 characters.

## How the match score works

`ResumeMatchService` lowercases the Watson keywords from both texts, then:

1. **Exact match:** keywords that appear in both lists.
2. **Partial match:** for each remaining job keyword, any word longer than 3 characters that
   appears inside a resume keyword counts as a match.

Score = matched job keywords ÷ total job keywords × 100. Recommendation bands: 80+ excellent,
60+ good, 40+ moderate, below 40 low.

## Project layout

```
app/Http/Controllers/JobApplicationController.php   CRUD + job-description analysis
app/Http/Controllers/ResumeMatchController.php      PDF upload + match endpoint
app/Services/WatsonNLUService.php                   All Watson NLU calls (one place to swap providers)
app/Services/ResumeMatchService.php                 PDF text extraction + matching algorithm
app/Models/JobApplication.php                       Eloquent model
database/migrations/..._create_job_applications_table.php
routes/api.php
```

## Run it locally

Requirements: PHP 8.4, Composer, a PostgreSQL database (Supabase works), and an IBM Watson NLU
instance.

```bash
git clone https://github.com/thembrk/job-tracker-api.git
cd job-tracker-api
composer install
cp .env.example .env
php artisan key:generate
# fill in DB_* and WATSON_NLU_API_KEY / WATSON_NLU_URL in .env
php artisan migrate
php artisan serve
```

## Known limits and what I'd do next

This was built as a portfolio project, not hardened for production:

- **No authentication yet.** The routes are open. Next step: put them behind Laravel Sanctum
  (already installed) and scope records per user.
- **TLS verification is off** in `WatsonNLUService` (`'verify' => false`, a local-dev workaround).
  It should use a proper CA bundle and read credentials from `config/services.php`.
- **`update()` saves `$request->all()`;** it should save only validated fields.
- **The `match_score` stored on a new application** is a placeholder (keyword count × 5, capped at
  100). The real resume-vs-job score comes from `/api/resume-match`.
- **Matching is keyword overlap,** so "JS" and "JavaScript" don't match. Synonym normalization or
  embeddings would fix that.
- **Watson calls are synchronous.** Queuing them and caching repeat job descriptions would cut
  latency and cost.
