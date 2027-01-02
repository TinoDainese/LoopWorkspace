# Feature Specification: AI Carb & Pre-Bolus Assistant in Loop (`Add Carbs` & `Settings`)

**Target Codebase:** `D:\git\github\LoopWorkspace` (`dev` branch)  
**Date:** January 2, 2027

---

## 1. Overview & Purpose

This feature streamlines meal logging and pre-bolus timing in Loop using an optional, user-configured **Multimodal LLM** (Vision + Text) combined with a **CGM-driven Pre-Bolus Timing Assistant**.

Once configured in **Settings**, new capabilities appear directly inside **Add Carb Entry** (`CarbEntryView`):
1. **Typeahead Meal Search & Text Input** (e.g., `"218g oatmeal"` or selecting a saved/recent meal + grams).
2. **Camera / Photo Plate Analysis** where the LLM identifies the meal components and estimates portion sizes from an image.
3. **Pre-Bolus Timing Guidance & Quick-Offset** based on current CGM glucose and trend arrow, helping set the carb entry `time` (meal start time) accurately for pre-bolusing.

The LLM returns a strict structured output that automatically populates:
- **Title / Food Type** (`foodType`)
- **Carbohydrates in grams** (`carbsQuantity` — always a single concrete integer, never a range)
- **Absorption Time** (`absorptionTime` in hours/minutes)

> **Safety Principle:** AI estimates only pre-populate the fields in `CarbEntryView` for review. The user must always inspect and confirm all values before tapping **Continue** to proceed to bolus calculation or saving to `CarbStore`.

---

## 2. LLM Selection & Model Strategy

The task requires four key capabilities:
1. **Multimodality (Vision):** Accurately estimate food items and portion weights from a plate photo.
2. **Structured Outputs (JSON Schema):** Guarantee machine-readable JSON without free-text wrappers or numeric ranges (e.g., `26`, never `"24-28"`).
3. **Low Latency (< 2–3 sec):** Fast enough for real-time mealtime entry on a phone.
4. **Strong Nutritional Knowledge:** Accurate carbohydrate density and glycemic/fat-protein absorption estimation.

| Role | Model | Why It Fits |
| :--- | :--- | :--- |
| **Primary Recommendation (Default)** | **Google Gemini 2.5 Flash** | Very low latency (~1–2s), strong visual portion estimation, strict `responseSchema` JSON enforcement, and low cost per request. |
| **High Precision (Complex Plates)** | **Google Gemini 2.5 Pro** or **OpenAI GPT-4o** | Better accuracy on complex restaurant plates with hidden fats/sugars/sauces. |
| **Flexible / Custom** | **OpenAI-compatible endpoint** (e.g., `gpt-4.1-mini` or custom proxy) | Allows switching providers without code changes. |

---

## 3. Architecture & Data Flow in `LoopWorkspace`

```mermaid
flowchart TD
    S["SettingsView -> LLMSettingsView"] -->|"API Key"| KC["iOS Keychain"]
    S -->|"Provider, Model, Enabled, Pre-Bolus Prefs"| UD["UserDefaults / AppStorage"]

    CEV["CarbEntryView (Add Carbs)"] -->|"Checks isReady"| GATE{"LLM enabled & key valid?"}
    GATE -->|"No"| STD["Standard Loop Add Carbs UI"]
    GATE -->|"Yes"| AI["Shows Typeahead + Camera + Pre-Bolus Banner"]

    AI -->|"Text: '218g oatmeal'"| SVC["LLMCarbEstimatorService"]
    AI -->|"Photo (resized JPEG)"| SVC
    KC --> SVC
    UD --> SVC

    SVC -->|"HTTPS + JSON Schema"| API["LLM API (Gemini / OpenAI)"]
    API -->|"LLMCarbAnalysisResult (JSON)"| SVC
    SVC -->|"Populates fields"| VM["CarbEntryViewModel"]
    VM -->|"carbsQuantity, foodType, absorptionTime, time"| CEV
```

---

## 4. Part 1: Configuration in `Settings`

### 4.1 Integration Point
- File: `Loop/Loop/Views/SettingsView.swift`
- Add a new section (`llmAssistantSection`) in `SettingsView` (placed below `favoriteFoodsSection` or `servicesSection`), navigating to `LLMSettingsView`.

### 4.2 Settings in `LLMSettingsView`
1. **Toggle:** *Enable AI Carb Assistant* (`isEnabled`)
2. **Provider (Picker):** `Google Gemini`, `OpenAI`, `Custom (OpenAI-Compatible)`
3. **Base URL (when Custom):** e.g., `https://api.openai.com/v1/chat/completions`
4. **Model Name:** Pre-filled per provider (e.g., `gemini-2.5-flash` or `gpt-4o-mini`), editable.
5. **API Key (`SecureField`):** Stored **exclusively in iOS Keychain** (never in `UserDefaults` or logs).
6. **Dietary Context (optional text):** e.g., `"Standard water-cooked oatmeal unless specified; European portion sizes."`
7. **Pre-Bolus Assistant Toggle:** *Enable Pre-Bolus Timing Guidance* (default: `true` when AI Assistant is enabled).
8. **"Test Connection" Button:** Sends a lightweight validation request and displays a success checkmark or actionable error message.

### 4.3 Activation Gate in `Add Carbs`
Expose `LLMConfigurationStore.shared.isReady`:
- Returns `true` **only when** `isEnabled == true`, model name is non-empty, and a non-empty API key exists in Keychain.

---

## 5. Part 2: New Capabilities in `Add Carbs` (`CarbEntryView`)

In `Loop/Loop/Views/CarbEntryView.swift`, a compact `CarbEntryLLMAssistantCard` is displayed above `mainCard` (when `isNewEntry == true` and `LLMConfigurationStore.shared.isReady == true`).

### 5.1 Typeahead: Meal Selection & Grams
- Text input field with placeholder: *"e.g. 218g oatmeal or choose a meal..."*
- **Local Typeahead Dropdown (instant, 0 API calls while typing):**
  - Combines `viewModel.favoriteFoods` with a local `RecentAIMeals` history (e.g., last 30 unique AI estimates stored locally).
  - If the user picks a saved meal with a known reference weight and types a new weight, it can either scale locally or be sent to the LLM.
- **Triggering the LLM Call:**
  - Triggered explicitly when the user taps **Return / "Estimate"** (never on every keystroke, avoiding wasted API calls and jitter).

### 5.2 Camera / Photo of Food or Plate
- Two compact buttons next to the input field:
  - **Camera** (`camera.fill`) — opens `UIImagePickerController` (`.camera`)
  - **Photo Library** (`photo`) — opens `PhotosPicker`
- **Optional Hint:** Any text currently in the input field (e.g., `"~200g, cooked with water, no sugar"`) is sent alongside the image as context.
- **Image Optimization:**
  - Downscaled in memory to max **1024 px** on the longest edge and compressed as **JPEG (quality 0.75)** (~100–250 KB) for fast upload on cellular networks.

---

## 6. Part 3: Pre-Bolus Timing Flow (CGM & Trend Arrow)

To support pre-bolusing safely and consistently before meals, `CarbEntryView` evaluates the latest CGM reading and trend arrow (via `CarbEntryViewModelDelegate.getGlucoseSamples` / `GlucoseStore`) and displays a color-coded **Pre-Bolus Timing Banner** with one-tap `time` offset chips.

### Decision Flow

```mermaid
flowchart TD
    Start["Meal Start: Check CGM Value & Trend Arrow"] --> Low{"BG < 4.5 mmol/L or downward arrow?"}
    Low -- "Yes" --> ActLow["No pre-bolus: Eat first, bolus at 0 min or +5 min after start"]
    Low -- "No" --> Mid{"BG 4.5 - 8.0 mmol/L and stable arrow?"}
    Mid -- "Yes" --> ActMid["Standard pre-bolus: Give full meal bolus 10-15 min BEFORE meal"]
    Mid -- "No" --> High{"BG > 8.0 mmol/L or upward arrow?"}
    High -- "Yes" --> ActHigh["Extended pre-bolus: Give bolus 15-20 min BEFORE meal (check IOB first!)"]
    High -- "No" --> ActMid

    style ActLow fill:#fff3cd,stroke:#ffc107,color:#856404
    style ActMid fill:#d4edda,stroke:#28a745,color:#155724
    style ActHigh fill:#d1ecf1,stroke:#17a2b8,color:#0c5460
```

### How It Integrates with `CarbEntryViewModel.time`
In Loop, setting `viewModel.time` in the future (within `LoopConstants.maxCarbEntryFutureTime`) tells Loop's prediction engine that the carbohydrates will be absorbed starting at that future timestamp, while allowing the bolus to be delivered **now**.

| Condition | Banner Style | Recommended Action | Quick-Tap `time` Chips |
| :--- | :--- | :--- | :--- |
| **BG < 4.5 mmol/L** (`< 81 mg/dL`) or downward arrow (`↓`, `↓↓`, `↘`) | Amber / Warning | **No pre-bolus:** Eat first, bolus at `0 min` or `+5 min` after meal start. | `Now (0m)`, `-5m (started)` |
| **BG 4.5 – 8.0 mmol/L** (`81 – 144 mg/dL`) & stable arrow (`→`) | Green / Standard | **Standard pre-bolus:** Give full meal bolus `10–15 min` **before** eating. | `+10m`, `+15m` |
| **BG > 8.0 mmol/L** (`> 144 mg/dL`) or upward arrow (`↑`, `↑↑`, `↗`) | Blue / Extended | **Extended pre-bolus:** Give bolus `15–20 min` **before** eating *(check active IOB first!)*. | `+15m`, `+20m` |

- Tapping a chip updates `viewModel.time = Date().addingTimeInterval(offset)` (clamped to `viewModel.minimumDate...viewModel.maximumDate`).
- If CGM data is unavailable or stale (> 15 min old), the banner notes *"No recent CGM reading"* and falls back to manual time selection.

---

## 7. Part 4: LLM Prompting & Structured Output

### 7.1 JSON Schema (`LLMCarbAnalysisResult`)
The LLM API call enforces strict JSON output matching:

```json
{
  "title": "Oatmeal (218 g)",
  "carbs_grams": 26,
  "absorption_hours": 2.5,
  "confidence": "high",
  "components": [
    {
      "name": "Cooked oatmeal (water)",
      "estimated_grams": 218,
      "carbs_grams": 26
    }
  ],
  "notes": "Standard water-cooked oatmeal (~12 g carbs/100 g). Medium absorption."
}
```

### 7.2 System Prompt Rules
1. **Single Integer Only:** Always return `carbs_grams` as a single rounded integer. **Never** return ranges (e.g., `"24-28"`).
2. **Meal Breakdown:** For plate photos, identify each component (starch, vegetables, protein, sauce), estimate weight using a standard ~25 cm plate/cutlery as scale, and sum total carbohydrates.
3. **Absorption Time (`absorption_hours`):**
   - Fast carbs (juice, candy, white bread without fat): `1.5 – 2.0` hours
   - Standard meals (oatmeal, rye bread, balanced plate): `2.5 – 3.5` hours
   - High-fat / high-protein meals (pizza, burger, cream sauces): `4.0 – 5.5` hours
   - Round to nearest `0.5` hour.

---

## 8. Part 5: Populating `CarbEntryViewModel`

`Loop/Loop/View Models/CarbEntryViewModel.swift` already exposes:
- `carbsQuantity: Double?`
- `foodType: String`
- `usesCustomFoodType: Bool`
- `absorptionTime: TimeInterval`
- `absorptionEditIsProgrammatic: Bool`
- `absorptionRimesRange: ClosedRange<TimeInterval>`
- `time: Date`

### New Helper Method in `CarbEntryViewModel`

```swift
func applyLLMAnalysis(_ result: LLMCarbAnalysisResult) {
    // 1. Carbohydrates (clamped to maxCarbEntryQuantity)
    let maxGrams = maxCarbEntryQuantity.doubleValue(for: preferredCarbUnit)
    carbsQuantity = min(max(Double(result.carbsGrams), 0), maxGrams)

    // 2. Title / Food Type
    selectedFavoriteFoodIndex = -1
    foodType = result.title
    usesCustomFoodType = true

    // 3. Absorption Time (clamped to LoopConstants.minCarbAbsorptionTime...maxCarbAbsorptionTime)
    let seconds = TimeInterval(result.absorptionHours * 3600)
    let clamped = min(max(seconds, minAbsorptionTime), maxAbsorptionTime)
    absorptionEditIsProgrammatic = true
    absorptionTime = clamped
    absorptionTimeWasEdited = true
}
```

### Transparency & Review UI
Below the AI input card, a collapsible breakdown displays:
- **Itemized components** (`result.components`)
- **Confidence badge** (`High` / `Medium` / `Low`) and `notes`
- **Clear / Reset** button if the user wants to discard the estimate.

---

## 9. Proposed File Structure in `Loop`

| File | Responsibility |
| :--- | :--- |
| `Loop/Loop/Models/LLMCarbAnalysis.swift` | `Codable` models (`LLMProvider`, `LLMCarbAnalysisResult`, `LLMMealComponent`, `PreBolusRecommendation`) |
| `Loop/Loop/Managers/LLMConfigurationStore.swift` | Stores settings in `UserDefaults` and API key in Keychain (`KeychainManager`) |
| `Loop/Loop/Services/LLMCarbEstimatorService.swift` | Builds Gemini / OpenAI HTTPS requests, downscales images, parses strict JSON |
| `Loop/Loop/Views/Settings/LLMSettingsView.swift` | Settings UI for provider, model, API key, pre-bolus toggle, and connection test |
| `Loop/Loop/Views/CarbEntryLLMAssistantCard.swift` | Typeahead input, camera/photo buttons, loading state, and component breakdown |
| `Loop/Loop/Views/PreBolusGuidanceBanner.swift` | CGM-driven 3-tier pre-bolus banner with quick-tap `time` offset chips |
| `Loop/Loop/Views/SettingsView.swift` | Adds `llmAssistantSection` |
| `Loop/Loop/Views/CarbEntryView.swift` | Conditionally integrates `CarbEntryLLMAssistantCard` and `PreBolusGuidanceBanner` |
| `Loop/Loop/View Models/CarbEntryViewModel.swift` | Adds `applyLLMAnalysis(_:)`, glucose/trend evaluation, and recent meal history |

---

## 10. Permissions & Edge Cases

1. **`Info.plist` (Loop target):**
   - `NSCameraUsageDescription`: *"Loop uses the camera to photograph meals for carbohydrate and absorption time estimation."*
   - `NSPhotoLibraryUsageDescription`: *"Loop accesses your photo library so you can select a meal photo for carbohydrate estimation."*
2. **Offline / Timeout / API Errors:**
   - Enforce a **15-second** request timeout. On failure, display an inline error message while keeping all standard `CarbEntryView` fields fully functional for manual entry.
3. **Privacy:**
   - Meal descriptions and photos are sent directly to the user-configured LLM provider only — no intermediary servers.
