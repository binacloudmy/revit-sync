# Clash Detection Plugin - Development Tasks

## Quick Reference

This document breaks down the clash detection plugin development into manageable tasks, organized by priority and dependencies.

---

## Phase 1: Foundation (MVP - Basic Clash Detection)

### Task 1: Create Data Models for Clash Detection ✓
**Priority:** HIGH | **Dependencies:** None

**Objective:** Implement data models for element selection and clash results

**Files to Create:**
- `RevitWebAppSync/Models/ElementSelectionSet.cs`
- `RevitWebAppSync/Models/ClashResult.cs`
- `RevitWebAppSync/Models/ClashReport.cs`

**ElementSelectionSet.cs Structure:**
```csharp
public class ElementSelectionSet
{
    public string SetName { get; set; } // "Set A" or "Set B"
    public List<string> SelectedCategories { get; set; }
    public List<string> SelectedLevels { get; set; }
    public List<string> SelectedWorksets { get; set; }
    public List<string> SelectedPhases { get; set; }
    public List<ElementId> SpecificElementIds { get; set; } // For "Current Selection"
    public bool SelectAll { get; set; }
    public int TotalElementCount { get; set; }
}
```

**ClashResult.cs Structure:**
```csharp
public class ClashResult
{
    public string ClashId { get; set; }
    public string ElementId1 { get; set; }
    public string ElementId2 { get; set; }
    public string ElementName1 { get; set; }
    public string ElementName2 { get; set; }
    public XYZ ClashPoint { get; set; }
    public string ClashType { get; set; } // "Hard", "Clearance", "Duplicate"
    public string Severity { get; set; } // "Critical", "Warning", "Info"
    public string Category1 { get; set; }
    public string Category2 { get; set; }
    public string Level1 { get; set; }
    public string Level2 { get; set; }
    public double OverlapVolume { get; set; } // For hard clashes
    public double ClearanceDistance { get; set; } // For clearance clashes
}
```

**ClashReport.cs Structure:**
```csharp
public class ClashReport
{
    public string ReportId { get; set; }
    public DateTime Timestamp { get; set; }
    public ProjectInfo ProjectInfo { get; set; }
    public List<string> FilesInvolved { get; set; }
    public ElementSelectionSet SetA { get; set; }
    public ElementSelectionSet SetB { get; set; }
    public double ToleranceUsed { get; set; }
    public int TotalClashCount { get; set; }
    public List<ClashResult> Clashes { get; set; }
    public Dictionary<string, int> ClashStatistics { get; set; } // e.g., "Walls vs Ducts": 23
}
```

**Testing:** Unit tests for JSON serialization/deserialization

---

### Task 2: Create ClashDetectionCommand Entry Point
**Priority:** HIGH | **Dependencies:** Task 1

**Objective:** Implement `IExternalCommand` for ribbon button

**Files to Create:**
- `RevitWebAppSync/ClashDetectionCommand.cs`

**Files to Modify:**
- `RevitWebAppSync/App.cs` (register ribbon button)

**Implementation Details:**
- Implements `IExternalCommand` interface
- Entry point for clash detection workflow
- Exception handling and user cancellation
- Returns `Result.Succeeded` or `Result.Failed`

**Ribbon Button Registration:**
- Tab: "Web App Sync" (existing tab)
- Text: "Clash Detection"
- Tooltip: "Run clash detection and sync report to server"
- Icons: 32x32 and 16x16 PNG

**Testing:** Verify button appears in ribbon, launches command properly

---

### Task 3: Implement Clash Detection Dialog UI (File + Element Selection)
**Priority:** HIGH | **Dependencies:** Task 2

**Objective:** Create comprehensive WPF dialog for file and element selection

**Files to Create:**
- `RevitWebAppSync/UI/ClashDetectionDialog.xaml`
- `RevitWebAppSync/UI/ClashDetectionDialog.xaml.cs`

**Dialog Layout (Two Main Sections):**

#### Section 1: File Selection
- Multi-select file browser (.rvt, .nwc, .ifc)
- File details display (path, size, last modified)
- File validation (existence, readability)
- Remember last directory (persist in config)
- "Load Categories" button (loads element categories from selected files)

#### Section 2: Element Selection (Set A vs Set B)
**Set A Panel (Left Side - Current Model):**
- Label: "Set A: Current Model Elements"
- TreeView with checkboxes showing:
  - All categories in current document (grouped by discipline)
  - Element count next to each category
- Filter options:
  - By Level (dropdown multi-select)
  - By Workset (dropdown multi-select)
  - By Phase (dropdown multi-select)
- Special options:
  - Checkbox: "Use Current Selection" (use elements selected in Revit)
  - Button: "Select All" / "Clear All"
- Status: "Selected: 1,234 elements from 5 categories"

**Set B Panel (Right Side - External Files):**
- Label: "Set B: External File Elements"
- Same TreeView structure as Set A
- Categories loaded after files selected
- If multiple files: show combined category list
- Same filter options and special buttons

**Quick Selection Presets (Top of dialog):**
- Dropdown or buttons for:
  - "Architecture vs Structure"
  - "Architecture vs MEP"
  - "Structure vs MEP"
  - "All vs All"
  - "Custom" (user-defined, can save)

**Settings Panel (Bottom):**
- Clash tolerance (numeric input, default: 0mm)
- Clash type checkboxes:
  - [ ] Hard Clash (geometric intersection)
  - [ ] Clearance Clash (within tolerance distance)
- Checkbox: "Include element names in report"

**Action Buttons:**
- "Run Clash Detection" (primary button)
- "Save Preset" (save current selection as preset)
- "Cancel"

**Validation:**
- Ensure at least one file selected
- Ensure Set A has at least one category selected
- Ensure Set B has at least one category selected
- Show validation errors in red text

**Consistent Styling:**
- Match existing `ProjectSelectionDialog` and `ProgressDialog`
- Use WPF Material Design or similar modern style

**Testing:**
- Manual UI testing - file selection, category loading, filters work
- Test with various file types and model sizes
- Verify element counts are accurate
- Test presets save/load correctly

---

### Task 4: Implement Core Clash Detection Service ⚡ CRITICAL
**Priority:** CRITICAL | **Dependencies:** Task 1, Task 3

**Objective:** Core clash detection logic using Revit API with element selection

**Files to Create:**
- `RevitWebAppSync/Services/ClashDetectionService.cs`
- `RevitWebAppSync/Services/ElementFilterService.cs` (helper for filtering elements)

**Key Methods:**
```csharp
public class ClashDetectionService
{
    public List<ClashResult> RunClashDetection(
        Document currentDoc,
        List<string> externalFiles,
        ElementSelectionSet setA,
        ElementSelectionSet setB,
        double tolerance,
        IProgress<int> progress,
        CancellationToken cancellationToken
    );

    public Dictionary<string, int> CalculateClashStatistics(List<ClashResult> clashes);

    private string GenerateClashId(Element elem1, Element elem2);

    private List<Element> FilterElementsBySelection(
        Document doc,
        ElementSelectionSet selectionSet
    );
}

public class ElementFilterService
{
    public List<string> GetAllCategories(Document doc);

    public int GetElementCountByCategory(Document doc, string categoryName);

    public List<Element> FilterByCategories(
        Document doc,
        List<string> categories
    );

    public List<Element> FilterByLevel(
        IEnumerable<Element> elements,
        List<string> levelNames
    );

    public List<Element> FilterByWorkset(
        IEnumerable<Element> elements,
        List<string> worksetNames
    );

    public List<Element> FilterByPhase(
        IEnumerable<Element> elements,
        List<string> phaseNames
    );
}
```

**Implementation Approach:**

**Step 1: Element Filtering**
1. Use `FilteredElementCollector` to get elements from Set A (current doc)
2. Filter by categories using `OfCategory(BuiltInCategory)`
3. Apply additional filters: Level, Workset, Phase
4. Load external files as `RevitLinkInstance`
5. Filter elements from Set B (external files) using same approach
6. Handle "Current Selection" option (use pre-selected ElementIds)

**Step 2: Clash Detection**
1. Iterate through Set A elements
2. For each element in Set A, check against all Set B elements
3. Use `ElementIntersectsElementFilter` for quick filtering
4. For potential clashes, get geometry:
   ```csharp
   GeometryElement geomA = elemA.get_Geometry(new Options());
   GeometryElement geomB = elemB.get_Geometry(new Options());
   ```
5. Extract solids and calculate intersection:
   ```csharp
   Solid intersection = BooleanOperationsUtils.ExecuteBooleanOperation(
       solidA, solidB, BooleanOperationsType.Intersect
   );
   ```
6. If intersection volume > 0: **Hard Clash**
7. If clearance < tolerance: **Clearance Clash**
8. Calculate overlap volume and clearance distance
9. Generate `ClashResult` with all details (IDs, names, location, category, level)

**Step 3: Result Generation**
1. Create ClashResult for each clash found
2. Get element names from parameters
3. Get level information
4. Calculate severity based on overlap volume
5. Update progress (report processed element count)
6. Check cancellation token regularly

**Step 4: Cleanup**
1. Dispose of geometry objects
2. Unload RevitLinkInstance properly
3. Clear collections to free memory

**Performance Optimizations:**
- Use BoundingBox intersection check before detailed geometry check
- Only process visible elements (configurable)
- Skip elements with no solid geometry
- Use spatial indexing for large element sets

**Testing:**
- Integration tests with sample Revit files
- Test with different element selections (categories, levels)
- Verify clash detection accuracy
- Memory leak testing (large models)
- Performance testing (measure time for different model sizes)

---

## Phase 2: Enhanced UX and Integration

### Task 4A: Implement Element Filter Service (Helper for Task 3 & 4)
**Priority:** HIGH | **Dependencies:** Task 1

**Objective:** Create service to load and filter elements by categories, levels, worksets

**Files to Create:**
- `RevitWebAppSync/Services/ElementFilterService.cs`

**Purpose:**
This service helps the Dialog (Task 3) populate category trees and helps the Clash Detection Service (Task 4) filter elements.

**Key Methods:**
```csharp
public class ElementFilterService
{
    // Get all available categories in document
    public List<CategoryInfo> GetAllCategories(Document doc)
    {
        // Returns: Category name, element count, discipline group
    }

    // Get all levels in document
    public List<string> GetAllLevels(Document doc);

    // Get all worksets in document
    public List<string> GetAllWorksets(Document doc);

    // Get all phases in document
    public List<string> GetAllPhases(Document doc);

    // Filter elements by selection set criteria
    public List<Element> GetFilteredElements(
        Document doc,
        ElementSelectionSet selectionSet
    );

    // Get element count for specific category
    public int GetElementCount(Document doc, string categoryName);
}

public class CategoryInfo
{
    public string Name { get; set; }
    public int ElementCount { get; set; }
    public string DisciplineGroup { get; set; } // "Architecture", "Structure", "MEP", "Other"
}
```

**Implementation Details:**
1. Use `FilteredElementCollector` to collect elements
2. Group categories by discipline (Architecture, Structure, MEP)
3. Count elements per category efficiently
4. Handle linked documents for Set B

**Testing:**
- Unit tests with test documents
- Verify category grouping is correct
- Test with models that have no levels/worksets

---

### Task 5: Integrate Progress Dialog for Clash Detection
**Priority:** MEDIUM | **Dependencies:** Task 4

**Objective:** Progress tracking and cancellation support

**Files to Modify/Create:**
- Extend existing `ProgressDialog.xaml` or create new dialog

**Progress Stages:**
1. Loading selected files
2. Running clash detection (% based on element count)
3. Generating report
4. Uploading to server

**Features:**
- Real-time progress bar
- Cancellation support (CancellationToken)
- Detailed status messages
- Error display with actionable messages

**Testing:** Manual testing - progress updates, cancellation works cleanly

---

### Task 6: Implement Clash Report Generation Service
**Priority:** MEDIUM | **Dependencies:** Task 4

**Objective:** Generate JSON clash reports

**Files to Create:**
- `RevitWebAppSync/Services/ClashReportService.cs`

**Key Methods:**
```csharp
public class ClashReportService
{
    public string GenerateReport(ClashReport reportData, string outputPath);
    public string FormatForAPI(ClashReport reportData);
    public void SaveToFile(string json, string filePath);
}
```

**Report Location:** `%TEMP%\RevitWebAppSync\ClashReports\`

**Testing:** Unit tests for JSON generation, file I/O

---

### Task 7: Extend API Service for Clash Report Upload
**Priority:** MEDIUM | **Dependencies:** Task 6

**Objective:** Upload clash reports to server

**Files to Modify:**
- `RevitWebAppSync/Services/ApiService.cs`

**New Endpoint:** `POST /api/clash-detection/report`

**Key Methods:**
```csharp
public async Task<string> UploadClashReport(
    ClashReport report,
    IProgress<int> progress
);
```

**Features:**
- Reuse existing authentication
- Track upload progress
- Retry logic (3 retries with exponential backoff)
- Return server response with report ID

**Configuration:** Add endpoint to `config.json`

**Testing:** Integration tests with test server, verify auth, test retry logic

---

### Task 8: Implement End-to-End Workflow Integration
**Priority:** HIGH | **Dependencies:** Task 5, Task 7

**Objective:** Connect all components into complete workflow

**Files to Modify:**
- `RevitWebAppSync/ClashDetectionCommand.cs` (Execute method)

**Workflow Steps:**
1. Show `FileSelectionDialog` → get files
2. Validate selections
3. Show `ProgressDialog`
4. Call `ClashDetectionService.RunClashDetection`
5. Call `ClashReportService.GenerateReport`
6. Call `ApiService.UploadClashReport`
7. Show success message with clash count
8. Cleanup temp files
9. Dispose resources

**Error Scenarios:**
- No files selected
- Invalid/corrupted files
- Clash detection failures
- Network/upload errors
- User cancellation

**Success Message:** `"Clash detection complete! Found {count} clashes. Report uploaded to server."`

**Testing:** End-to-end manual testing - success path, error cases, cancellation

---

## Phase 3: Polish and Configuration

### Task 9: Add Clash Detection Configuration Settings
**Priority:** LOW | **Dependencies:** Task 7

**Objective:** Configuration options for clash detection

**Files to Modify:**
- `RevitWebAppSync/Utils/ConfigManager.cs`
- `config.json`

**Configuration Keys:**
```json
{
  "ClashDetection": {
    "DefaultTolerance": 0.0,
    "EnableCancellation": true,
    "GenerateHTMLReport": false,
    "MaxFileSizeMB": 500,
    "SupportedExtensions": [".rvt", ".nwc"],
    "AutoUploadToServer": true,
    "ApiEndpoint": "/api/clash-detection/report"
  }
}
```

**Testing:** Settings load correctly, UI reflects config, persistence works

---

### Task 10: Create Ribbon Icons for Clash Detection Button
**Priority:** LOW | **Dependencies:** Task 2

**Objective:** Design button icons

**Files to Create:**
- `RevitWebAppSync/Resources/clash_icon_32x32.png`
- `RevitWebAppSync/Resources/clash_icon_16x16.png`

**Icon Design:**
- Red/orange warning symbol or overlapping elements
- Transparent background
- Consistent with existing sync icons

**Alternative:** Use stock Revit icons initially

**Testing:** Visual verification in Revit ribbon

---

### Task 11: Add Comprehensive Error Handling and Logging
**Priority:** MEDIUM | **Dependencies:** Task 8

**Objective:** Robust error handling throughout workflow

**Files to Modify:**
- All service files

**Features:**
- Try-catch in all service methods
- Log to: `%TEMP%\RevitWebAppSync\logs\clash-detection.log`
- User-friendly error messages (not raw exceptions)
- Stack trace logging for debugging

**Error Types:**
- File loading errors
- Revit API exceptions
- Network errors
- Invalid data errors
- Out of memory errors

**Log Format:** `[TIMESTAMP] [LEVEL] [Component] Message`

**Testing:** Test error scenarios, verify logging output

---

## Phase 4: Advanced Features (Deferred)

### Task 12: Performance Optimization for Large Models
**Priority:** LOW | **Dependencies:** Task 8, Task 11
**Status:** DEFERRED

**Optimizations:**
- Element category filtering
- Spatial indexing
- Chunked processing
- Parallel processing
- Memory management

**Target Performance:**
- 10k-50k elements: 1-5 minutes
- 50k-100k elements: 5-15 minutes

---

### Task 13: Documentation and User Guide
**Priority:** LOW | **Dependencies:** Task 8
**Status:** DEFERRED

**Files to Update:**
- `README.md` (add clash detection section)
- Create `docs/clash-detection.md`

**Content:**
- Usage instructions
- Configuration options
- Troubleshooting
- API contract
- Screenshots

---

## Current Status

- **PRD Created:** ✅ `.taskmaster/docs/prd.md`
- **Tasks Defined:** ✅ 13 tasks identified
- **Ready to Start:** Task 1 (Create Data Models)

## Recommended Development Order

### Sprint 1: MVP Foundation
1. Task 1: Data Models
2. Task 2: Command Entry Point
3. Task 10: Icons (can be done in parallel)

### Sprint 2: Core Functionality
4. Task 3: File Selection Dialog
5. Task 4: Clash Detection Service ⚡
6. Task 5: Progress Dialog

### Sprint 3: Integration
7. Task 6: Report Generation
8. Task 7: API Upload
9. Task 8: End-to-End Workflow

### Sprint 4: Polish
10. Task 9: Configuration
11. Task 11: Error Handling & Logging

### Future Enhancements
12. Task 12: Performance (when needed)
13. Task 13: Documentation (ongoing)

---

## Quick Start

**To begin development:**

```bash
# Start with Task 1
# Create the data models first - they're needed by everything else
# Location: RevitWebAppSync/Models/

1. Create ClashResult.cs
2. Create ClashReport.cs
3. Add JSON serialization attributes
4. Write unit tests
```

**Next Steps:**
- Once models are complete, move to Task 2 (Command)
- Tasks 1-4 form the critical path to a working MVP
- Tasks can be parallelized after foundation is complete
