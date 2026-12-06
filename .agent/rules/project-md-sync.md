# Project MD Auto-Sync Rule (emg-attendance-app)

Whenever you finish any code edit, fix, or feature in **emg-attendance-app**:

1. Update `PROJECT_MD.md` (keep it secret-free: Overview/Explanation, Project Structure tree, and Recent History / What's Done).
2. Stage and commit `PROJECT_MD.md` together with your code changes before pushing to GitHub (`git push`).
3. If the `gdrive` CLI is available in your environment, also update the matching doc in Google Drive folder **`AI station MD`** in-place:
   ```powershell
   gdrive mutate update 1pryPHZ8271Ik-hI7MjP8ojG9k9lp3LRG PROJECT_MD.md
   ```
