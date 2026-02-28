# Git'i başlatın
git init

# Tüm dosyaları ekleyin
git add .

# İlk commit'i yapın
git commit -m "İlk sürüm: Kırgızistan Rehberim yayında"

# GitHub deponuzu bağlayın (KULLANICI_ADINIZ kısmını kendi adınızla değiştirin)
git remote add origin https://github.com/KULLANICI_ADINIZ/kirgizistan-rehberim.git

# Kodları gönderin
git branch -M main
git push -u origin main
