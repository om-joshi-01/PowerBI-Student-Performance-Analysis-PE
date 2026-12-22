

# 🎓 Student Performance Dashboard


## 📸 Dashboard Preview

![Student Performance Dashboard](./assets/student-performance-dashboard.png)

> **Asset path:** Save the screenshot as `assets/student-performance-dashboard.png`, relative to this README. File names are case-sensitive on GitHub.

---

## 📌 Executive KPI Summary

| Metric | Value | Shown In |
|---|---:|---|
| Total Students | **1,000** | KPI card |
| Average Attendance % | **90.05%** | KPI card |
| Average Score % | **49.87%** | KPI card |
| Behaviour Records Total | **6.5K** | Donut chart centre |

*Values reflect the captured view, with all slicers set to **All**.*

---

## 🧭 Dashboard Views & Visual Breakdown

### Navigation & Slicer Rail

| Slicer | Captured State | Purpose |
|---|---|---|
| Class | All | Compare or isolate classes |
| Section | All | Narrow to a section |
| Subject | All | Focus on a single subject |
| Term | All | Review a specific term |

### Subject Wise Average Score (Column Chart)

| Math | Science | English | History | Geography |
|:---:|:---:|:---:|:---:|:---:|
| 51 | 50 | 50 | 50 | 49 |

Displayed averages fall within a narrow 2-point band, so no subject stands out sharply at the aggregate level.

### Behaviour Type Distribution (Donut Chart, 6.5K)

- **Categories:** Disruptive, Late, Helpful, Participative, Absent without notice
- **Visual read:** The five segments appear broadly even
- **Implication:** Three categories describe concerns (Disruptive, Late, Absent without notice), so they appear to make up the majority of records

### Performance Trend By Terms (Area Line Chart)

| X-axis Position | Term | Plotted Value |
|:---:|---|---:|
| 1 | Term 2 | 10,035 |
| 2 | Term 1 | 9,990 |
| 3 | Term 3 | 9,975 |

> ⚠️ **Data-modelling observations**
> - Terms appear as **Term 2 → Term 1 → Term 3**, which is consistent with sorting by value rather than chronology. The downward slope should not be read as a decline over time.
> - The values do not look like average score percentages. The underlying measure may be a sum or record count: `[Verify in PBIX]`.
> - The y-axis starts near 9,970, which visually magnifies a difference of only 60 (about 0.6%).

### Student Details (Table)

| Column | Description |
|---|---|
| StudentID | Student identifier |
| Student Name | Full name |
| Gender | Student gender |
| Sum of Class | Summed class value |
| Average Score % | Student-level average score |

**Total row:** Sum of Class = **6,328** · Average Score % = **49.87%**

---

## 🎨 Design System & Palette

Colour codes are visual approximations from the screenshot. Confirm exact values in the PBIX theme.

| Element | Style |
|---|---|
| Header and sidebar | Deep navy `#0B1D78` |
| Cards | Crisp white on a light grey canvas |
| Column bars | Electric blue `#0088FF` |
| KPI icon badges | Soft lavender and mint |
| Trend visual | Blue line with a soft pink area fill |
| Donut categories | Navy, purple, orange, pink and blue |
| Typography | Rounded, handwritten-style font `[Verify in PBIX]` |

**Layout hierarchy:** title bar → KPI cards → comparison visuals → trend and student detail, with slicers fixed in the left rail.

---

## 🧮 Data Model & DAX Measures

Table names, column names, relationships and measure logic are not visible in the dashboard. Everything marked `[Verify in PBIX]` must be confirmed before publishing.

| Model Item | Value |
|---|---|
| Data source | `[Verify in PBIX]` |
| Fact table(s) | `[Verify in PBIX]` |
| Dimension table(s) | `[Verify in PBIX]` |
| Relationships and cardinality | `[Verify in PBIX]` |

<details>
<summary><b>DAX note: Total Students</b></summary>

Template only, not the verified formula:

```text
Total Students =
    [Verify in PBIX: aggregation over student table and ID column]
```

Confirm that the key used is unique for each student.

</details>

<details>
<summary><b>DAX note: Average Attendance %</b></summary>

Template only, not the verified formula:

```text
Average Attendance % =
    AVERAGE ( [Verify in PBIX: attendance table and column] )
```

Confirm whether attendance is averaged per record or per student.

</details>

<details>
<summary><b>DAX note: Average Score %</b></summary>

Template only, not the verified formula:

```text
Average Score % =
    AVERAGE ( [Verify in PBIX: score table and column] )
```

Confirm the score scale and whether any weighting applies.

</details>

<details>
<summary><b>DAX note: Filtered and additive measures</b></summary>

Templates only, not verified formulas:

```text
Filtered Measure =
    CALCULATE (
        [Verify in PBIX: base measure],
        [Verify in PBIX: filter condition]
    )

Additive Total =
    SUM ( [Verify in PBIX: table and numeric column] )
```

</details>

---

## 💡 Analytical Insights

- **Scores are the main concern:** The overall average is **49.87%**, while average attendance is **90.05%**. These headline figures alone do not show how attendance relates to scores.
- **The pattern is broad:** Every subject averages between 49 and 51, so support may be needed across subjects. Check class, section and student distributions first.
- **Behaviour deserves a closer look:** Break down concern categories by class and term to find where they cluster.
- **Validate the data:** The near-even subject and behaviour results should be checked against the source, including whether this is sample data.

---

## 🛠️ Improvement Roadmap

| Priority | Action | Reason |
|:---:|---|---|
| High | Check StudentID uniqueness and relationships | `S0001` repeats across different student names in the visible rows |
| High | Sort terms with a numeric `TermOrder` column | Restores Term 1 → 2 → 3 order |
| High | Validate the trend measure and use Average Score % if intended | Aligns the visual with its "Performance" title |
| High | Set Class to **Don't summarize** | Adding class numbers (6,328) has no analytical meaning |
| Medium | Add score-band and at-risk student views | Shows what the ~50% average hides |
| Medium | Analyse attendance against score | Tests for a relationship between the two |
| Low | Add data labels or percentages to the donut | Makes category comparison precise |

---

