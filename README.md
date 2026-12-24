# Benim Haber Bültenim

## Kurulum (bir kez, bilgisayardan)
1. github.com'da ücretsiz hesap açın, **Public** ve boş bir depo oluşturun (ör. `haber`).
2. "uploading an existing file" ile `main.py`, `feeds.yaml`, `requirements.txt`, `README.md` yükleyin.
3. **Add file > Create new file** deyin, ad olarak `.github/workflows/haber.yml` yazın,
   `haber.yml` içeriğini yapıştırıp kaydedin. (Gizli klasör sürükle-bırakta atlanabilir.)
4. aistudio.google.com'dan ücretsiz API anahtarı alın (faturalandırma açmayın).
5. Depoda **Settings > Secrets and variables > Actions > New repository secret**:
   ad `GEMINI_API_KEY`, değer anahtarınız.
6. vercel.com'da hesap açın, **Account Settings > Tokens** bölümünden token oluşturun.
7. Bilgisayarda Node.js kurun, boş bir klasörde `npx vercel link` çalıştırıp yeni proje oluşturun.
   `.vercel/project.json` içindeki `orgId` ve `projectId` değerlerini not edin.
8. GitHub Secrets'a `VERCEL_TOKEN`, `VERCEL_ORG_ID`, `VERCEL_PROJECT_ID` ekleyin.
9. Aynı ekranda **Variables** sekmesine `SITE_URL` ekleyin: Vercel adresiniz, ör. `https://projeadi.vercel.app`.
10. **Actions > Haber bülteni > Run workflow** ile ilk çalıştırmayı yapın.

## Dinleme
- Web: Vercel adresiniz
- Podcast uygulaması: `https://projeadi.vercel.app/feed.xml`

Bültenler 3 gün yayında kalır (`main.py` içinde `SAKLA_GUN`). Silme, sonraki çalışmada yapılır.

## Kaynak yönetimi
GitHub'da `feeds.yaml` dosyasını açın, kalem simgesiyle düzenleyip kaydedin.

## Sorun olursa
Actions sekmesinde kırmızı çalışmaya tıklayıp hata satırlarına bakın.
"KAYNAK HATASI" veya "haber bulunamadı" yazan site için adresi ya da `secici` değerini düzeltin.
