# TMM GOVERNANCE

## 1. Canonical Source
Türkçe metin TMM'nin normatif/canonical kaynağıdır. İngilizce metin resmî eşlenmiş sürümdür.

## 2. TR/EN Parity Rule
Her iki dil aynı TMM sürüm numarasını, madde numaralarını, teknik tabloları ve blueprint revizyonunu taşır. Türkçe normatif bir değişiklik yapıldığında İngilizce eşleniği aynı değişiklik setinde güncellenmeden sürüm tamamlanmış sayılmaz.

## 3. Terminology Rule
Makam, usul, seyir, karar, güçlü, asma karar, Düm–Tek, dem, Meydan, Hâne ve Terennüm gibi TMM'nin kurucu Türkçe terimleri İngilizce metinde ilk kullanımda açıklanır; teknik kimliği kaybettirecek biçimde Batı teorisi terimleriyle ikame edilmez.

## 4. Versioning
- v0.x: geliştirme taslakları; değiştirilebilir.
- v1.0: ilk LOCK sürümü.
- LOCK/HARD LOCK hükümleri açık kurucu onayı olmadan değiştirilemez.
- Her anlamlı değişiklik CHANGELOG.md içinde kayıt altına alınır.

## 5. Update Protocol
1. Güncel `main` okunur.
2. Değişiklik doğru canonical dosyaya konsolide edilir; sona geçici blok eklenmez.
3. Tekrar, eksik hüküm, madde numarası ve TR/EN parity kontrol edilir.
4. Blueprint değişikliği anayasa hükmünü sessizce değiştiremez.
5. Diff incelenir.
6. CHANGELOG güncellenir.
7. Ancak bu kontrollerden sonra update tamamlanmış sayılır.

## 6. Document Boundaries
- `tr/TMM_ANAYASA.md` ve `en/TMM_CONSTITUTION.md`: türün anayasal/normatif hükümleri.
- `tr/blueprint/MEYDAN-I-AHIR.md` ve İngilizce eşleniği: İlk Manifesto Eseri'nin uygulama blueprint'i.
- `CHANGELOG.md`: tek ortak sürüm kaydı.
- `docs`: terminoloji ve destekleyici teknik referanslar.
