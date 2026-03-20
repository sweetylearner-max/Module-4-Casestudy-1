# Background Task for Data Updates

An Android app that uses **WorkManager** to schedule one-time and periodic background tasks for fetching and updating data from an API, with progress tracking and network constraints.

---

## Output Screenshots
<p align="center">
  <img src="https://github.com/user-attachments/assets/0742bfd4-60c1-4103-ae3c-4ea83cf068ee" width="22%"/>
  <img src="https://github.com/user-attachments/assets/34128e20-11bb-4465-9767-9578ef06a43e" width="22%"/>
  <img src="https://github.com/user-attachments/assets/ede77a10-ba40-4ba1-9d2e-6074cc4be218" width="22%"/>
  <img src="https://github.com/user-attachments/assets/8a7cb9e8-b047-42fa-ab78-15a4f941a5c8" width="22%"/>
</p>

---

## Features

- **One-Time Task** — runs immediately with `OneTimeWorkRequest`
- **Periodic Task** — repeats every 15 minutes with `PeriodicWorkRequest`
- **Cancel Tasks** — cancels both task types via tags / unique work name
- **Manual Refresh** — direct data fetch via ViewModel coroutine
- **Constraints** — requires `NETWORK_CONNECTED` + battery not low
- **Progress Updates** — `setProgress()` reports: Starting → Fetching → Saving → Completed
- **Work Status** display — Enqueued / Running / Succeeded / Failed / Cancelled
- **Exponential backoff** retry on failure

---

## WorkManager Flow

```
OneTimeWorkRequest ──► DataUpdateWorker.doWork()
                           │
                           ├─ setProgress("Starting data update...")
                           ├─ setProgress("Fetching data...")
                           ├─ repository.fetchDataFromApi()
                           ├─ setProgress("Saving data...")
                           ├─ repository.saveData(data)
                           └─ setProgress("Update completed!")
                               Result.success()
```

---

## Project Structure

```
src/main/java/project/background/
├── MainActivity.kt          ← WorkManager scheduling & status observation
├── MainViewModel.kt         ← LiveData, coroutines, manual refresh
├── DataUpdateWorker.kt      ← CoroutineWorker with progress updates
├── DataRepository.kt        ← API fetch + local data save
├── ApiService.kt            ← Retrofit API interface
├── NotificationHelper.kt    ← Work completion notifications
└── BackgroundApplication.kt ← App-level WorkManager init
```

---

## Requirements

- Android Studio Hedgehog or later
- Min SDK: 24
- Language: Kotlin
- Libraries: WorkManager, Retrofit, ViewModel, LiveData, Coroutines
- Theme: Material3 Purple (`#6200EE`)
