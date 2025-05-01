# 📝 Multitool Select/Deselect All Buttons Not Showing Correctly

## 📚 Context

In the **Multitool** view, users reported that the **Select All** and **Deselect All** buttons were not appearing or behaving correctly. This hindered efficient page management when handling large PDFs.

The issue [#3206](https://github.com/Stirling-Tools/Stirling-PDF/issues/3206) detailed:
- Buttons should appear when page selection is enabled.
- Disable "Select All" when all pages are selected.
- Disable "Deselect All" when no pages are selected.
- Automatically deselect pages when exiting Page Select mode.

---

## 🛠️ Solution

**PR:** [#3404](https://github.com/Stirling-Tools/Stirling-PDF/pull/3404) by *JoseQuintas2003*.

### 🎨 Frontend

- **`PdfContainer.js`**  
  ➔ Introduced a new `toggleDeselectAll` method.  
  ➔ Refactored selection/deselection logic for accuracy and reliability.  
  <img width="1396" alt="image" src="https://github.com/user-attachments/assets/7ed58e5d-9e79-4b34-88ef-d8ba9ad919b4" />
  <img width="1397" alt="image" src="https://github.com/user-attachments/assets/c8c58782-0a8e-4ce0-b980-b2ec0c104de1" />  
  <img width="1396" alt="image" src="https://github.com/user-attachments/assets/53e967f1-5d51-4fa9-8925-bb769a75b684" />
  <img width="1397" alt="image" src="https://github.com/user-attachments/assets/a00d5b22-5203-4683-a197-763a9a6c290f" />

- **`multi-tool.html`**  
  ➔ Updated `onclick` handlers for Select/Deselect All buttons.  
  ➔ Fixed visibility and enabling/disabling logic.  
  <img width="1402" alt="image" src="https://github.com/user-attachments/assets/d19ea164-c14b-4f20-a3de-76e927c6c3f1" />

---

## 🖥️ UI Behavior (after fix)

1. **No pages selected** → Only "Select All" button enabled.
2. **Some pages selected** → Both buttons visible and enabled.
3. **All pages selected** → Only "Deselect All" button enabled.
4. **Page Select turned off** → All selections cleared, both buttons hidden.

---

## 🎯 Impact

- Improved user experience for multitool selection management.
- Fixed longstanding selection bugs.
- Simplified and clarified the frontend logic.

---

## 🔗 Links
- [Issue #3206 — Multitool select/deselect all button not showing correctly](https://github.com/Stirling-Tools/Stirling-PDF/issues/3206)
- [Pull Request #3404 — Multi tool select buttons bug](https://github.com/Stirling-Tools/Stirling-PDF/pull/3404)
