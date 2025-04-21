<hr>
<h1>📡 API Reference</h1>
<p>Welcome to the API documentation for <strong>Should I Go Exercise Today</strong>!<br>
This page describes the available endpoints, parameters, and expected usage.</p>
<hr>
<h2>🌐 Base URL</h2>
<pre><code>http://localhost:3000/api
</code></pre>
<hr>
<h2>🕒 Time Intervals</h2>
<p>These time intervals are used across many endpoints:</p>
<ul>
<li>
<p><strong>Dawn</strong> (07:00 - 09:00)</p>
</li>
<li>
<p><strong>Morning</strong> (09:00 - 11:00)</p>
</li>
<li>
<p><strong>Noon</strong> (11:00 - 13:00)</p>
</li>
<li>
<p><strong>Afternoon</strong> (13:00 - 15:00)</p>
</li>
<li>
<p><strong>Late Afternoon</strong> (15:00 - 17:00)</p>
</li>
</ul>
<hr>
<h2>📘 API Endpoints</h2>
Note: all of the return value are json.
<br><br>

API | Path | Description
-- | -- | --
Suggestion at [time] | /suggestion | Returns whether you should go exercise at a specific time interval. JSON: { suggestion, description }
People prediction at [time] | /people-at | Predicts the number of people expected at the basketball court at a given time.
People prediction now | /people-now | Predicts the number of people expected right now, based on weather and location.
Average people at [time] | /average-people | Returns the average number of people at KU basketball court during a time interval.
Max people at [time] | /max-people | Returns the maximum number of people ever seen at KU court during a time interval.
Min people at [time] | /min-people | Returns the minimum number of people seen at KU court during a time interval.
Heatstroke risk at [time] | /heatstroke-risk | Return heatstroke risk of the provided location at the provided time.
<hr>

<h2>🧾 Request Parameters</h2>

| **Parameter** | **Required For**         | **Description**                                                                 |
|---------------|--------------------------|---------------------------------------------------------------------------------|
| `time`        | All time-based endpoints | One of the predefined time intervals (e.g., `"Dawn"`).                          |
| `lat`         | `/suggestion`            | Latitude of the location.                                                      |
| `lon`         | `/suggestion`            | Longitude of the location.                                                     |
| `percent`     | `/people-*` (optional)   | Set to `true` to return number of people as a **percentage** of the max.       |
