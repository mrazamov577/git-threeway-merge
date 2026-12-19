# 3-way (true) merge va konfliktni hal qilish

Git laboratoriya ishi — merge va rebase usullari.

Branchlar ajralib ketganda Git umumiy ajdod (merge-base), main va feature asosida birlashtiradi. Bir xil qator ikkala branchda o'zgarsa konflikt yuzaga keladi.

## Asosiy buyruqlar

```bash
git merge-base main feature
git merge feature -m "3-way merge: feature -> main"
git merge bugfix         # CONFLICT
# fayl.txt qo'lda tuzatiladi
git add fayl.txt && git commit
```

## Tarix

```
*   39d9edf Merge bugfix: konflikt hal qilindi
|\  
| * ab9be59 bugfix: satr2 tuzatildi
* | bd6b3e2 main: satr2 o’zgardi
* |   ae3d1b1 3-way merge: feature -> main
|\ \  
| |/  
|/|   
| * 1beec97 feature: feature.txt
* | b340502 main: main.txt
|/  
* 470b120 Initial commit
```
