<hr>
<h1>🧪 Test Plan</h1>
<p><strong>ID:</strong> 1<br>
<strong>Application:</strong> <em>Should I go exercise today</em><br>
<strong>Build Version:</strong> Beta</p>
<hr>
<h2>📘 Introduction</h2>
<p>This test plan is for testing the web application <strong>“Should I go exercise today”</strong>.</p>
<hr>
<h2>✅ Features to Be Tested</h2>
<ul>
<li>
<p>The home page suggestion</p>
</li>
<li>
<p>The request for API</p>
</li>
</ul>
<hr>
<h2>🧠 Test Strategy</h2>
<ul>
<li>
<p>Use <strong>Selenium</strong> to mimic user interaction with the web application.</p>
</li>
<li>
<p>Use <strong><code inline="">requests</code></strong> library to test the APIs.</p>
</li>
</ul>
<hr>
<h2>🧪 Test Types</h2>
<ul>
<li>
<p>End-to-End Tests</p>
</li>
<li>
<p>API Tests</p>
</li>
</ul>
<hr>
<h2>📌 Test Scenarios &amp; Test Cases</h2>
<h3>🏠 Using the Home Page</h3>
<h4><strong>Test Case 1: User sees the suggestion for the current time with location enabled</strong></h4>

Field | Description
-- | --
ID | 1
Summary | Goes into the home page
Steps to Replicate | 1. Go to the home page
  | 2. Ensure location is enabled
Actual Result | The page displays a suggestion for the current time
Expected Result | The page displays a suggestion for the current time
Detected Build Version | Beta

#### **Test Case 2: User clicks on a time interval button with location enabled**

| Field | Description |
|-------|-------------|
| **ID** | 2 |
| **Summary** | Click on "Afternoon" button |
| **Steps to Replicate** | 1. Go to the home page  <br>2. Click on “Afternoon” button |
| **Actual Result** | The page displays a suggestion for the afternoon time |
| **Expected Result** | The page displays a suggestion for the afternoon time |
| **Detected Build Version** | Beta |

---

### 🌐 Use APIs

#### **Test Case 3: User requests `/suggestion` with latitude and longitude**

| Field | Description |
|-------|-------------|
| **ID** | 3 |
| **Summary** | Request `/suggestion` |
| **Steps to Replicate** | 1. Call `localhost/suggestion` with the following JSON body: <br>```json<br>{ "lat": 10.3212, "Lon": 13.1323 }<br>``` |
| **Actual Result** | ```json<br>{ "suggestion": "YES", "Description": "The weather is great today." }<br>``` |
| **Expected Result** | ```json<br>{ "suggestion": "YES", "Description": "The weather is great today." }<br>``` |
| **Detected Build Version** | Beta |

---

#### **Test Case 4: User requests `/people-at` with a time interval name**

| Field | Description |
|-------|-------------|
| **ID** | 4 |
| **Summary** | Request `/people-at` |
| **Steps to Replicate** | 1. Call `localhost/people-at` with the following JSON body: <br>```json<br>{ "time": "Dawn" }<br>``` |
| **Actual Result** | `3` |
| **Expected Result** | `3` |
| **Detected Build Version** | Beta |

---



