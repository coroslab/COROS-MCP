# Changelog

[English](CHANGELOG.md) | [中文](CHANGELOG.zh.md) | [Back to README](../README.md)

Explore COROS MCP updates.

### 2026-12-17

- Added support for importing FIT activity files individually or in bulk via ZIP archives.
- Added support for viewing saved routes and downloading GPX files.
- Added support for viewing saved map markers and markers recorded during activities.
- Added support for querying running and cycling personal records.
- Added support for logging body weight and viewing weight history.
- Added support for viewing all-day heart rate trends and detailed sleep stages.
- Added support for viewing historical fitness metrics and recovery status.
- Expanded activity details to include associated gear, weather, recovery heart rate, climbing routes, and more.
- Added support for viewing checkpoint splits.
- Added support for submitting feedback and product suggestions to COROS through AI.
- Improved several tools and fixed some known issues.

> **Coming Soon**
>
> We plan to introduce MCP Events in January 2027, along with the ability to create and sync strength workouts to COROS.

### 2026-11-16

- Added an “in progress” indicator for ongoing activities and improved FIT file retrieval messages.

### 2026-10-29

- Use AI to import GPX and KML route files into COROS. Once imported, view them in the COROS app and sync them to your watch for navigation.

### 2026-10-23

- Removed the `analyzeActivityDetail` tool.
- Fixed an issue that prevented some AI clients (including Gemini and DSH) from loading COROS tools ([#10](https://github.com/coroslab/COROS-MCP/issues/10)).
- Fixed some known issues.

### 2026-09-21

- Use AI to create road running, trail running, and cycling plans and workouts based on your fitness and goals, and sync them to COROS. Plans must be 4–16 weeks long.
- Save to your Training Plan Library or Workout Library without a start date, or schedule on your Training Calendar starting anytime from today to 14 days from now.
- Search and edit plans and workouts with AI; delete them in the COROS app.

### 2026-09-09

- COROS is now listed in the Doubao plugin directory. Add it directly without manual configuration.

### 2026-08-27

- COROS is now listed in the Workbuddy connector directory. Add it directly without manual configuration.

### 2026-07-24

- COROS is now listed in the [Claude connector directory](https://claude.ai/directory/coros). Add it directly without manual configuration.

### 2026-07-01

- COROS is now listed in the [ChatGPT plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6a0694cbb2608191bbefb74ba810ab68). Add it directly without manual configuration.

### 2026-06-24

- Improved Skill login and tool calling for the stateless MCP endpoint.

### 2026-06-23

- Support querying workout split data.
- Support querying workout feedback and notes.
- Support retrieving workout record `.fit` files, including GPS and second-by-second data; limited to 50 file requests per calendar day.
- Fixed issues that caused workout summary data to be missing in some cases.
- Support querying menstrual cycle data.
- Support querying stress time-series data.
- Support querying health check time-series data.
- Support querying sleep HRV time-series data.
- Fixed several known issues.

### 2026-05-19

- Added cross-region login with a unified endpoint: `https://mcp.coros.com/mcp`.

### 2026-05-09

- Added Skill access: `npm install -g coros-mcp`.

### 2026-05-05

Initial launch with queries for:

- Workout records, workout summaries, and training schedules.
- Fitness metrics: VO2max, Running Performance, threshold pace, and race predictions.
- Training status: weekly training load, training volume assessment, and recovery status.
- Daily health data: steps, calories, workout duration, sleep, average heart rate, average HRV, average stress, and resting heart rate.
- User information and linked devices.
