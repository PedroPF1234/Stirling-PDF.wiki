# 📝 Remove Read-Only Properties of Form Fields

## 📚 Context

In PDF forms, fields can be locked as read-only, preventing editing even when users have permission to modify the document. This feature allows Stirling-PDF users to automatically remove those read-only properties, improving flexibility and usability.

The issue [#2965](https://github.com/Stirling-Tools/Stirling-PDF/issues/2965) proposed:
- ✅ Clear read-only flags from form fields.
- ✅ Support both AeroForm flags and XFA locks.
- ✅ Provide a simple user interface.

---

## 🛠️ Solution

The following contributions were made in [PR #3423](https://github.com/Stirling-Tools/Stirling-PDF/pull/3423):

### ⚙️ Backend
- Created `UnlockPDFFormsController.java` to expose an API endpoint for removing read-only flags from PDF forms.
- Updated `OtherWebController.java` to serve the new web page.
- Updated `EndpointConfiguration.java` to route requests to the new API functionality.

### 🎨 Frontend
- Added `unlock-pdf-forms.html` as the page template for the new tool.
- Updated `navElements.html` to include a navigation link to the new tool.
- Updated `home-legacy.html` to display a tool card for the feature.

### 🌐 Localization
- Added translation keys in **all language properties files** (`messages_*.properties`):
  - Tool title
  - Tool page title
  - Tool description
  - Tool page header
  - Submit button label
  - Tool page tags

---

## 📄 Changes to the Source Code Files

### ⚙️ Backend

- 📄 `UnlockPDFFormsController.java`  
  ➔ Handles PDF processing to remove read-only flags.  
  <img width="719" alt="image" src="https://github.com/user-attachments/assets/6b82a124-e3e6-49be-9b62-10aab2c5df63" />
  <img width="740" alt="image" src="https://github.com/user-attachments/assets/a4b29a69-38c4-48f4-940c-5960476b999b" />
  <img width="718" alt="image" src="https://github.com/user-attachments/assets/1a3c0d26-aae0-4586-be28-57da4dd06b10" />

- 📄 `OtherWebController.java`  
  ➔ Serves the new web tool page.  
  <img width="1401" alt="image" src="https://github.com/user-attachments/assets/10bfd6fe-09ba-4a2d-af3c-0250a23a37ab" />

- 📄 EndpointConfiguration.java`
  ➔ Routes requests to the new functionality.
  <img width="1399" alt="image" src="https://github.com/user-attachments/assets/3fbe6b8d-975e-4f51-a459-3de7df3418df" />

---

### 🎨 Frontend

- 📄 `unlock-pdf-forms.html`  
  ➔ User interface for the tool.  
  <img width="1399" alt="image" src="https://github.com/user-attachments/assets/5be99959-470f-4a74-a970-e09a44e29445" />

- 📄 `navElements.html`  
  ➔ Navigation link added for the tool.  
  <img width="1397" alt="image" src="https://github.com/user-attachments/assets/53b9f5da-cc7e-488b-9728-39ff3ca58bd2" />

- 📄 `home-legacy.html`  
  ➔ Tool card added for the feature.  
  <img width="1399" alt="image" src="https://github.com/user-attachments/assets/8e073724-53f9-452e-976e-20d3644bfb5c" />

---

### 🌐 Localization

- 📄 `messages_*.properties`  
  ➔ Added translation keys for all supported languages.  

---

## 🎯 Impact

- Allows users to unlock PDF form fields easily.
- Supports multiple locking mechanisms.
- Enhances Stirling-PDF's usability for form editing.

---

## 🔗 Links
- [Issue #2965 — Remove read-only properties of form fields](https://github.com/Stirling-Tools/Stirling-PDF/issues/2965)
- [Pull Request #3423 — Remove read-only from forms](https://github.com/Stirling-Tools/Stirling-PDF/pull/3423)
