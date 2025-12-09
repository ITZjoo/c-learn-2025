# apaan itu bang

 # Pindah ke branch tujuan (main)
  git checkout main

  # Merge branch week-1 ke main
  git merge week-1

  # Push hasil merge ke GitHub
  git push origin main

  2. Merge dengan strategi berbeda:

  # Merge dengan fast-forward (lebih bersih jika memungkinkan)
  git merge --ff-only week-1

  # Merge tanpa fast-forward (selalu buat commit merge)
  git merge --no-ff week-1

  # Merge dengan squash (gabungkan semua commit jadi 1)
  git merge --squash week-1

  3. Jika ada conflict (konflik):

  Jika ada konflik saat merge:
  # Lihat file yang konflik
  git status

  # Edit file yang konflik, lalu:
  git add <file-yang-sudah-diperbaiki>
  git commit -m "Resolve merge conflict"