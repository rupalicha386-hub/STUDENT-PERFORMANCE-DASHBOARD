# STUDENT-PERFORMANCE-DASHBOARD

# 🎓 Student Performance Dashboard

## 📌 Project Overview

The **Student Performance Dashboard** is an interactive Power BI project designed to analyze student academic performance, subject-wise scores, term-wise progress and student behaviour.

The dashboard helps users understand student performance through KPI cards, charts, tables, slicers, conditional formatting and drillthrough functionality.

## 🎯 Project Objectives

- Analyze student academic performance.
- Compare average scores across subjects.
- Track performance across different terms.
- Analyze student behaviour.
- Identify individual student performance.
- Make data easier to understand through interactive visualizations.

## 🛠️ Tools & Technologies

- Microsoft Power BI
- Data Visualization
- Data Analysis
- KPI Cards
- Interactive Slicers
- Conditional Formatting
- Drillthrough
- Bookmarks

## 📊 Dashboard Pages

### 1. Student Performance Dashboard

The first page provides an overview of student performance.

**KPI Cards**

- **Class:** Displays the class-related value used in the report.
- **Average Score:** Shows the average student score.
- **% Score:** Displays the percentage score.

**Charts & Visualizations**

| Visualization | Explanation |
|---|---|
| Clustered Column Chart | Compares average scores across different subjects. |
| Line Chart | Displays average score trends across terms. |
| Donut Chart | Shows the distribution of student behaviour types. |
| Gauge | Displays the behaviour count measure. |
| Student Table | Shows Student ID, Name, Average Score and % Score. |
| Subject Table | Displays Subject, Class, Maximum Score and Average Score. |

### 2. Student Profile Dashboard

The second page provides detailed student information using Drillthrough.

It includes:
- Student Name
- Gender
- Section
- Class
- Subject
- Score
- Average Score
- Percentage Score
- Maximum Score
- Status
- Term
- Behaviour Type and Behaviour Count

This page helps users examine individual student records.

## 🎛️ Interactive Slicers

The dashboard includes three slicers:

**1. Subject Slicer**

Allows users to filter dashboard information by subject.

**2. Term Slicer**

Helps users view student performance for a selected term.

**3. Section Slicer**

Allows users to filter students according to their section.

### How Slicers Work

When a user selects a subject, term or section, the connected dashboard visuals update according to the selection.

## 🎨 Conditional Formatting

Conditional formatting is applied to the student percentage score table.

- 🟢 Green: Percentage score above 80%.
- 🔴 Red: Percentage score below 40%.
- Other scores: Default formatting.

This makes it easier to identify different score ranges.

## 🔍 Drillthrough Functionality

Drillthrough is implemented using **StudentID**.

Users can select a student from the main dashboard and navigate to the Student Profile Dashboard to view detailed information about that student.

The Keep all filters option helps retain the relevant filter context.

## 🔖 Bookmarks

The report also contains bookmarks to support saved report views and navigation.

## 📈 Dashboard Visualization Flow

```mermaid
flowchart TD
    A[Student Performance Dashboard]
    A --> B[KPI Cards]
    A --> C[Subject-wise Column Chart]
    A --> D[Term-wise Line Chart]
    A --> E[Behaviour Donut Chart]
    A --> F[Student Performance Table]
    G[Subject, Term and Section Slicers] --> A
    F --> H[Drillthrough using StudentID]
    H --> I[Individual Student Profile]
```

## 💡 Key Benefits

- Easy student performance analysis.
- Interactive filtering using slicers.
- Visual comparison of subject-wise scores.
- Term-wise performance analysis.
- Quick identification of score ranges.
- Detailed individual student analysis.
- Better understanding of student behaviour.

## 🏁 Conclusion

The Student Performance Dashboard provides an interactive way to analyze student academic data using Microsoft Power BI.

By combining KPI cards, charts, slicers, conditional formatting, bookmarks and drillthrough, this project makes student performance analysis more organized, understandable and efficient.

---

**Project Name:** Student Performance Dashboard  
**Tool Used:** Microsoft Power BI  
**Project Type:** Data Analysis & Data Visualization
