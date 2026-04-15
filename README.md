# Real Estate Registry Web3

Bu loyiha ko‘chmas mulk savdosi uchun Web3 platforma hisoblanadi. Tizim:

- uy, yer va ofislarni blockchain’da ro‘yxatdan o‘tkazadi;
- mulk egasini admin orqali tekshiradi;
- mulkni sotish yoki boshqa shaxsga o‘tkazadi;
- hujjatlarni URI va checksum bilan blockchain tarixiga bog‘laydi;
- hujjatlarga kim kira olishini belgilaydi;
- mulkning to‘liq tarixini ko‘rsatadi.

## Texnologiyalar

- Solidity + Hardhat 3
- Ethers v6
- Vanilla frontend + MetaMask
- Sepolia testnet uchun deploy tayyor
- Netlify / Vercel / GitHub Pages kabi bepul static hosting uchun frontend tayyor

## Asosiy smart contract funksiyalari

- `verifyOwner(address,string)` - mulk egasini verifikatsiya qiladi
- `registerProperty(...)` - property qo‘shadi
- `updatePropertyDetails(...)` - mulk ma’lumotlarini yangilaydi
- `addDocument(...)` - hujjat biriktiradi
- `grantViewerAccess(...)` / `revokeViewerAccess(...)` - ko‘rish huquqi
- `grantEditorAccess(...)` / `revokeEditorAccess(...)` - tahrirlash huquqi
- `listPropertyForSale(...)` - sotuvga chiqaradi
- `buyProperty(...)` - ETH orqali sotib oladi
- `transferProperty(...)` - to‘g‘ridan-to‘g‘ri boshqa verified owner ga o‘tkazadi
- `getDocuments(...)` - faqat ruxsatli walletlarga hujjatlarni ko‘rsatadi
- `getHistory(...)` - property tarixini qaytaradi

## Lokal ishga tushirish

```powershell
npm install
npm run compile
npm run demo
```

## Localhost deploy

1-terminal:

```powershell
npm run node
```

2-terminal:

```powershell
npm run deploy:localhost
```

Deploy bo‘lgach `frontend/contract-config.json` avtomatik yaratiladi.

Frontendni ochish:

```powershell
npm run serve:frontend
```

So‘ng brauzerda `http://127.0.0.1:4173` ni oching va MetaMask orqali `localhost 31337` networkga ulang.

## Sepolia deploy

`.env` yarating:

```env
SEPOLIA_RPC_URL=https://eth-sepolia.g.alchemy.com/v2/YOUR_KEY
SEPOLIA_PRIVATE_KEY=0xYOUR_PRIVATE_KEY
```

Keyin:

```powershell
npm run deploy:sepolia
```

Deploy bo‘lgach `frontend/contract-config.json` ichidagi `contractAddress` va `network` yangilanadi.

## Free serverlarga deploy

### Frontend

Bu frontend static bo‘lgani uchun quyidagi bepul platformalarga osongina deploy qilinadi:

1. GitHub Pages
2. Netlify
3. Vercel

Deploy uchun publish directory: `frontend`

### Smart contract

Smart contract Sepolia ga deploy qilinadi. Free RPC sifatida:

1. Alchemy free tier
2. Infura free tier
3. Ankr free tier

## GitHub ga joylash

```powershell
git init
git add .
git commit -m "Build Web3 real estate registry platform"
git branch -M main
git remote add origin https://github.com/USERNAME/REPO_NAME.git
git push -u origin main
```

## Eslatma

- Blockchain’da katta hajmdagi fayllarni saqlash qimmat. Shu sababli contract ichida hujjatning `URI` va `checksum` saqlanadi.
- Hujjatlar uchun IPFS, Pinata, Web3.Storage yoki Lighthouse ishlatish tavsiya etiladi.
- Men lokal loyiha kodini tayyorlab bera olaman, lekin GitHub push va public deploy uchun sizning GitHub hamda hosting akkaunt tokenlaringiz kerak bo‘ladi.
