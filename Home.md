<hr>
<h1>🏃‍♂️ Should I Go Exercise Today?</h1>
<p>Welcome to the <strong>"Should I Go Exercise Today?"</strong> project — a smart assistant to help users make informed decisions about outdoor exercise based on real-time weather and community activity data.</p>
<hr>
<h2>🌟 Project Overview</h2>
<p>This web application helps people decide whether or not they should go outside to exercise by analyzing:</p>
<ul>
<li>
<p>🌦️ Current weather conditions</p>
</li>
<li>
<p>👥 Percentage of people who typically exercise at that time</p>
</li>
<li>
<p>☀️ Heatstroke risk based on environmental data</p>
</li>
</ul>
<p>It also visualizes the <strong>relationship between weather and outdoor activity trends</strong>, helping users stay both <strong>fit and safe</strong>.</p>
<hr>
<h2>🚀 Features</h2>
<ul>
<li>
<p>✅ <strong>Personalized Suggestions</strong><br>
Get a simple yes/no recommendation like:</p>
<blockquote>
<p><em>“You should go! The weather is perfect today.”</em></p>
</blockquote>
</li>
<li>
<p>📊 <strong>History Exercise Stats</strong><br>
View max, min, and average numbers of people exercising throughout the whole month of data collection.</p>
</li>
<li>
<p>🔮 <strong>Predictions</strong><br>
Estimate how many people will exercise at future time intervals (or right now) using predictive models.</p>
</li>
<li>
<p>🧠 <strong>Heatstroke Risk Score</strong><br>
Get a number representing the current environmental risk for heat-related illness.</p>
</li>
</ul>
<hr>
<h2>📡 Public APIs</h2>
<p>These are the APIs exposed to users and front-end services:</p>

Endpoint | Method | Description
-- | -- | --
/suggestion | POST | Returns a text-based suggestion based on location and weather
/people-at | POST | Returns the percentage of people exercising at a given time interval
/stats | GET | Returns max, min, and average exercise counts during the day
/predict-people | POST | Predicts exercise participation for a given time interval
/heatstroke-risk | POST | Returns a numeric value indicating the risk of heatstroke at a location


<hr>
<h2>🧪 Testing</h2>
<p>The project includes:</p>
<ul>
<li>
<p>✅ End-to-End Tests using Selenium</p>
</li>
<li>
<p>✅ API Tests using Python's <code inline="">requests</code> library</p>
</li>
<li>
<p>✅ Test coverage for all endpoints and common use cases</p>
</li>
</ul>
<p>📄 See: <a href="https://chatgpt.com/c/Test-Plan">Test Plan</a> for full details.</p>
<hr>
<h2>📌 Status</h2>
<blockquote>
<p>🛠️ <strong>Version:</strong> Beta<br>
🎯 Major features implemented<br>
🐞 Currently in active testing phase</p>
</blockquote>
<hr>
<h2>📚 Pages in This Wiki</h2>
<ul>
<li>
<p><a href="https://chatgpt.com/c/Test-Plan">Test Plan</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/API-Reference">API Reference</a></p>
</li>
<li>
<p><a href="https://chatgpt.com/c/Deployment-Guide">Deployment Guide</a></p>
</li>
</ul>
<hr>

