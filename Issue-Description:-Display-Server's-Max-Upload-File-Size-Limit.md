# 📂 Display Server's Max Upload File Size Limit

## 📚 Context
In large file processing applications like **Stirling-PDF**, server upload limits (e.g., Nginx settings) can silently block user uploads without clear feedback. Users attempting to upload large files might face confusing failures if the server's upload limit is exceeded without any prior warning.

The issue [#2903](https://github.com/Stirling-Tools/Stirling-PDF/issues/2903) proposed a solution to this:
- ✅ Add a **configurable max upload file size** in the server settings.
- ✅ Display this limit clearly on the user interface.
- ✅ Validate file uploads to prevent oversized submissions.

## 🛠️ Solution

The following contributions were made in [PR #3334](https://github.com/Stirling-Tools/Stirling-PDF/pull/3334):

### ⚙️ Backend
- **New Configuration Option**:
  - Added a setting (`fileUploadLimit`) in the YAML configuration for defining the **maximum upload file size**. An empty string will be interpreted as no limit. Setting a number between 0 and 999 followed by one of the following strings ```"KB", "MB", "GB"``` will define the upload limit.
- **File Size Validation**:
  - Backend logic enforces this limit and exposes it through Thymeleaf beans for frontend templates.
- **Localization Support**:
  - Added localized warning messages for file size enforcement in English and Portuguese.

### 🎨 Frontend
- **UI Update**:
  - Display the maximum upload size dynamically on the upload form.
- **Client-Side Enforcement**:
  - Block users from selecting/uploading files exceeding the configured limit.

---

## 📄 Changes to the Source Code Files

### ⚙️ Backend

- 📄 [`settings.yml.template`](https://github.com/PedroPF1234/Stirling-PDF/blob/eac8ee6a56c8f54997c210d8f8f88862916ac72d/src/main/resources/settings.yml.template)  
  ➔ Added a new configuration property `fileUploadLimit` for setting the upload size limit in bytes.  
  <img width="1395" alt="image" src="https://github.com/user-attachments/assets/662a9873-2a07-4120-a110-6417333caebe" />


- 📄 [`ApplicationProperties.java`](https://github.com/PedroPF1234/Stirling-PDF/blob/eac8ee6a56c8f54997c210d8f8f88862916ac72d/src/main/java/stirling/software/SPDF/model/ApplicationProperties.java#L280)  
  ➔ Mapped the `fileUploadLimit` value from YAML configuration into the application.  
  <img width="1400" alt="image" src="https://github.com/user-attachments/assets/a3bbc192-52ff-4b39-995f-ad87e5a84d72" />

- 📄 [`AppConfig.java`](https://github.com/PedroPF1234/Stirling-PDF/blob/eac8ee6a56c8f54997c210d8f8f88862916ac72d/src/main/java/stirling/software/SPDF/config/AppConfig.java)  
  ➔ Added a Thymeleaf bean to expose the upload limit for frontend usage.  
  <img width="1398" alt="image" src="https://github.com/user-attachments/assets/473d4269-69fb-4be7-89be-1a6d91f96263" />

- 📄 [`GlobalUploadLimitWebController.java`](https://github.com/PedroPF1234/Stirling-PDF/blob/eac8ee6a56c8f54997c210d8f8f88862916ac72d/src/main/java/stirling/software/SPDF/controller/web/GlobalUploadLimitWebController.java)  
  ➔ Created a `@ControllerAdvice`-annotated controller to inject upload limit attributes into all views.  
  <img width="1400" alt="image" src="https://github.com/user-attachments/assets/51aa900a-d639-4c94-baf3-cb95d77c98ab" />

- 📄 [`messages_en.properties`](https://github.com/PedroPF1234/Stirling-PDF/blob/eac8ee6a56c8f54997c210d8f8f88862916ac72d/src/main/resources/messages_en.properties)  
  ➔ Added localized English messages for upload limit warnings.  
  <img width="1398" alt="image" src="https://github.com/user-attachments/assets/c1cfea7a-e543-474e-833e-561904b6b5d2" />

- 📄 [`messages_pt_PT.properties`](https://github.com/PedroPF1234/Stirling-PDF/blob/eac8ee6a56c8f54997c210d8f8f88862916ac72d/src/main/resources/messages_pt_PT.properties)  
  ➔ Added localized Portuguese messages for upload limit warnings.  
  <img width="1396" alt="image" src="https://github.com/user-attachments/assets/1906192e-2f90-4f52-94e5-9064850e53b7" />

---

### 🎨 Frontend

- 📄 [`common.html`](https://github.com/PedroPF1234/Stirling-PDF/blob/eac8ee6a56c8f54997c210d8f8f88862916ac72d/src/main/resources/templates/fragments/common.html)  
  ➔ Updated the upload form to dynamically show the maximum upload size limit.  
  <img width="1400" alt="image" src="https://github.com/user-attachments/assets/d95b7be6-509d-42f9-99cd-fe33d193c997" />

- 📄 [`downloader.js`](https://github.com/PedroPF1234/Stirling-PDF/blob/eac8ee6a56c8f54997c210d8f8f88862916ac72d/src/main/resources/static/js/downloader.js)  
  ➔ Modified the upload logic to respect the upload limit.  
  <img width="1400" alt="image" src="https://github.com/user-attachments/assets/35b60033-96d4-40fe-9061-a5f84bbd5b7e" />

- 📄 [`fileInput.js`](https://github.com/PedroPF1234/Stirling-PDF/blob/eac8ee6a56c8f54997c210d8f8f88862916ac72d/src/main/resources/static/js/fileInput.js)  
  ➔ Implemented client-side file size validation before allowing uploads.  
  <img width="1396" alt="image" src="https://github.com/user-attachments/assets/3654f53a-a641-4cfc-9aa7-6dc4ae83043b" />

---

## 🎯 Impact
- Improves user experience by informing users of upload size constraints.
- Prevents oversized uploads from reaching backend servers.
- Provides flexible control over allowed upload file sizes for server administrators.

---

## 🔗 Links
- [Issue #2903 — Feature Request: Display Server's Max Upload Limit](https://github.com/Stirling-Tools/Stirling-PDF/issues/2903)
- [Pull Request #3334 — Upload File Size Limit](https://github.com/Stirling-Tools/Stirling-PDF/pull/3334)
