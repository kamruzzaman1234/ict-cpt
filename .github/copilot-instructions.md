# Project: ICT Q&A Chat (Laravel)

## What this app does
A ChatGPT-style web app for ICT (Information & Communication Technology) exam preparation.
- An admin adds questions and answers through an admin panel.
- A user types an ICT question in a chat interface.
- The app searches the admin-provided questions in the database and instantly shows the matching answer.
- If nothing matches, the app says no answer was found and saves the user's query so the admin can answer it later.
- No external AI API is used in this phase.

## Tech stack
- Laravel (use the version already in this project), PHP 8.2+
- Database: Microsoft SQL Server (connection name: sqlsrv)
- Admin panel: Filament 3
- Chat UI: Livewire 3 + Tailwind CSS
- Language: content is in Bangla and English (Unicode). Use nvarchar-compatible columns.

## Rules
- Do NOT use $table->fullText() or whereFullText() (not supported on SQL Server).
- Every paginated query must have an orderBy.
- Put search logic in a service class (app/Services/QuestionSearchService.php), not in controllers.
- Use Form Requests for validation, Eloquent relationships, and eager loading.
- Follow PSR-12 and Laravel conventions. Add short comments only where logic is not obvious.
- Never hardcode secrets. Use .env and config().
- After each change, tell me which files you created or edited and which artisan commands I should run.