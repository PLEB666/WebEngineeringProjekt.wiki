# How Open Website
1. Download Code
2. Terminal
   * `cd Frontend`
   * `npm install`
   * `npm install react-router-dom`
   * `npm install react-icons --save`
     * if Skripts not allowed
          * `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`
3. Open start-all.bat

<br>
<br>
<br>

## Running project locally (dev)

Start backend in one terminal:

```powershell
cd Backend
.\gradlew.bat bootRun
```

Start frontend dev server in another terminal:

```powershell
cd Frontend
npm install
npm run dev
```

Vite is configured to proxy `/api` to the backend running on http://localhost:8080 to avoid CORS issues in development.
>>
