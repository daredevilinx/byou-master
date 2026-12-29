# BYou Master - Paket Auto-Deploy Siap Upload (v12)

Target: https://byou-master.web.app (Project ID: byou-master)

## Cara Pakai (Paling Singkat)
1. Ekstrak ZIP ini, lalu upload SEMUA file & foldernya ke branch `main` repo GitHub kamu
   (boleh langsung lewat "Add file -> Upload files" di HP).
   Workflow sudah otomatis mendeteksi file baik di dalam `public/` maupun di root repo.
2. Pastikan secret `FIREBASE_SERVICE_ACCOUNT_BYOU_MASTER` sudah diisi dengan kunci JSON BARU
   (setelah kunci lama dihapus di Firebase Console).
3. Selesai! Setiap kali kamu upload/edit file, GitHub Actions otomatis deploy ke Firebase Hosting.
   Kamu juga bisa memicu ulang manual lewat tab Actions -> Run workflow.
