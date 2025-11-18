# ✅ Zadanie 1 – Tworzenie i uruchamianie pierwszej aplikacji Expo

**Cel:**  
Utworzenie i uruchomienie nowego projektu Expo (telefon, przeglądarka i emulator) z wykorzystaniem **Expo Router** i **TypeScript**.

---

## 1️ Wymagania wstępne
- Zainstaluj najnowszą wersję **Node.js LTS**.
- Zainstaluj aplikację **Expo Go** na swoim telefonie (Google Play / App Store).
- *(Opcjonalnie)* Zainstaluj **Android Studio** z emulatorem Androida.

---

## 2️ Stwórz nowy projekt

```bash
# wewnątrz folderu warsztatowego
npx create-expo-app@latest Hello_World_App --template
```

W kreatorze instalacji wybierz **"Blank + TypeScript"**.

> 💡 Projekt będzie wykorzystywał nowy system routingu oparty na plikach (folder `app/`).  
> Edytuj swój główny ekran w pliku `app/index.tsx`. 

---

## 3️ Uruchom serwer deweloperski

```bash
cd 2_Hello_World
npm install
npm start
```

To otwiera **Expo DevTools (Metro bundler)** w przeglądarce.

### Skróty w terminalu:
- `a` → otwórz w emulatorze Androida
- `i` → otwórz w symulatorze iOS (tylko macOS)
- `w` → otwórz w przeglądarce internetowej
- `r` → zrestartuj bundler

---

## 4️ Uruchom na fizycznym urządzeniu (Expo Go)

Zeskanuj kod QR z DevTools za pomocą aplikacji **Expo Go**.

Upewnij się, że twój telefon i komputer są w **tej samej sieci Wi-Fi**.

Na iOS zacznij od:

```bash
npx expo start --tunnel
```

---

## 5️ Uruchom w przeglądarce (Web)

```bash
npx expo start --web
```

Lub po prostu naciśnij **`w`** w działającym terminalu.

---

## 6️ Uruchom w emulatorze Androida

Zacznij od:

```bash
npx expo start
```

Następnie naciśnij **`a`**.

Alternatywnie, zbuduj i uruchom pełny natywny projekt (zwykle niepotrzebne na tym etapie):

```bash
npx expo run:android
```

---

## 7️ Fast Refresh

Otwórz `app/index.tsx` i zmień coś w JSX.

Zapisz — ekran natychmiast się zaktualizuje dzięki **Fast Refresh** (który zastąpił stary "Hot Reload").

---

✅ **Gotowe!** Pomyślnie utworzyłeś i uruchomiłeś swoją pierwszą aplikację Expo na telefonie, w przeglądarce i w emulatorze.
