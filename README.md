# ShiftTrack

**Submitted by:** Stacy Dorce
**Z Number:** Z23561583

## Table of Contents

1. [Overview](#overview)
2. [Product Spec](#product-spec)
3. [Wireframes](#wireframes)
4. [Schema](#schema)

## Overview

### Description

ShiftTrack is an iOS application designed to help individuals manage multiple jobs, track their working hours, and calculate estimated earnings. Users can add jobs with different hourly pay rates, record their work shifts, account for unpaid breaks, and view weekly and biweekly earnings. The application simplifies work schedule management and helps users better understand their income.

### App Evaluation

- **Category:** Productivity / Finance
- **Mobile:** This application is designed for iOS devices using SwiftUI.
- **Story:** Helps individuals manage multiple jobs, organize their work schedules, and estimate their income in one convenient location.
- **Market:** Hourly employees, college students, part-time workers, and individuals working multiple jobs.
- **Habit:** Users can use the application daily to record their shifts and weekly to review their hours and earnings.
- **Scope:** The application focuses on managing jobs, tracking work hours, and calculating estimated earnings.

## Product Spec

### 1. User Stories (Required and Optional)

**Required Must-have Stories**

- [ ] User can view a dashboard displaying total working hours and estimated earnings.
- [ ] User can add multiple jobs with different hourly pay rates.
- [ ] User can add work shifts with a date, start time, end time, and unpaid break duration.
- [ ] User can automatically calculate total working hours and estimated gross earnings.
- [ ] User can view their work shift history.
- [ ] User can edit and delete recorded shifts.
- [ ] User can view weekly and biweekly earnings.
- [ ] User can save job and shift information across application sessions.

**Optional Nice-to-have Stories**

- [ ] User can set weekly income goals.
- [ ] User can receive notifications for upcoming shifts.
- [ ] User can view earnings through visual charts.
- [ ] User can assign different colors to each job.
- [ ] User can export their work shift history.

### 2. Screen Archetypes

- [ ] **Home Dashboard Screen**
  - User can view total weekly working hours.
  - User can view estimated weekly earnings.
  - User can view upcoming work shifts.
  - User can navigate to the Add Shift screen.

- [ ] **Jobs Screen**
  - User can add multiple jobs.
  - User can enter a job name and hourly pay rate.
  - User can view their saved jobs.

- [ ] **Add Shift Screen**
  - User can select a job.
  - User can enter the date, start time, end time, and unpaid break duration.
  - User can view calculated working hours and estimated earnings.
  - User can save the shift.

- [ ] **Shift History Screen**
  - User can view previously recorded shifts.
  - User can edit or delete existing shifts.
  - User can view the hours and earnings associated with each shift.

- [ ] **Earnings Screen**
  - User can view weekly and biweekly earnings.
  - User can view total working hours.
  - User can view an earnings breakdown for each job.

### 3. Navigation

**Tab Navigation** (Tab to Screen)

- [ ] Home Dashboard
- [ ] Jobs
- [ ] Shift History
- [ ] Earnings

**Flow Navigation** (Screen to Screen)

- [ ] **Home Dashboard Screen**
  - Leads to Add Shift Screen.
  - Leads to Shift History Screen.

- [ ] **Jobs Screen**
  - Leads to Add Job Screen.
  - Returns to Jobs Screen after saving a job.

- [ ] **Add Shift Screen**
  - Returns to Home Dashboard after saving a shift.

- [ ] **Shift History Screen**
  - Leads to Edit Shift Screen.
  - Returns to Shift History after editing or deleting a shift.

- [ ] **Earnings Screen**
  - Allows users to switch between weekly and biweekly earnings summaries.

## Wireframes

![ShiftTrack Wireframes](wireframes.png)

The wireframes illustrate the five primary screens of the ShiftTrack application: Home Dashboard, Jobs, Add Shift, Shift History, and Earnings.

### [BONUS] Digital Wireframes & Mockups

<img width="970" height="1235" alt="wireframes png" src="https://github.com/user-attachments/assets/662952b8-ceaf-4a41-b909-55318b10c14e" />


### [BONUS] Interactive Prototype

An interactive prototype may be developed during future milestones.

## Schema

### Models

**Job**

| Property | Type | Description |
| --- | --- | --- |
| id | UUID | Unique identifier for each job |
| name | String | Name of the job or employer |
| hourlyRate | Double | Hourly pay rate |
| createdAt | Date | Date the job was added |

**Shift**

| Property | Type | Description |
| --- | --- | --- |
| id | UUID | Unique identifier for each shift |
| job | Job | Associated job |
| date | Date | Scheduled work date |
| startTime | Date | Starting time of the shift |
| endTime | Date | Ending time of the shift |
| breakMinutes | Int | Duration of unpaid breaks in minutes |
| hourlyRate | Double | Hourly pay rate recorded for the shift |
| totalHours | Double | Calculated working hours after unpaid breaks |
| estimatedPay | Double | Estimated gross earnings for the shift |

### Networking

ShiftTrack will use SwiftData to store job and shift information locally on the user's device. The application does not require an external API or network connection for its core functionality.

**Home Dashboard Screen**

- Retrieve saved shifts.
- Calculate total weekly hours and estimated earnings.

**Jobs Screen**

- Create new job records.
- Retrieve saved job records.

**Add Shift Screen**

- Retrieve available jobs.
- Create and save new shift records.
- Calculate total working hours and estimated earnings.

**Shift History Screen**

- Retrieve previously saved shifts.
- Update existing shift records.
- Delete selected shift records.

**Earnings Screen**

- Retrieve shift records within a selected date range.
- Calculate weekly and biweekly gross earnings.
- Calculate total earnings for each job.

All data operations will be performed locally using SwiftData.

