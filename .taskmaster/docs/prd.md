# Clash Detection Plugin - Product Requirements Document

## Overview
Extend the existing RevitWebAppSync add-in with clash detection functionality that allows users to run clash detection between the current Revit model and selected external files, then sync the clash report to the web application server.

**Problem:** Users need to identify clashes (spatial conflicts) between different Revit models or disciplines (e.g., architectural vs. MEP) and have those results synced to a centralized web application for review and coordination.

**Solution:** Add a "Clash Detection" command button that guides users through file selection, runs clash detection using Revit's API, generates a report, and syncs results to the server.

**Value:** Streamlines coordination workflows by automating clash detection and centralizing results in the web application where teams can review and resolve issues collaboratively.

## Core Features

### 1. Clash Detection Command Button
- Add new ribbon button "Clash Detection" in the "Web App Sync" tab
- Icon: 32x32 and 16x16 PNG icons for clash detection (red/orange warning symbol)
- Command launches clash detection workflow when clicked
- Available when a Revit document is open

### 2. File and Element Selection Dialog
- **WPF dialog with two main sections:**

#### File Selection Section
- Select files to clash against current model
- Support multiple file selection (multi-select enabled)
- File type filtering: .rvt, .nwc, .ifc files
- Display file details: path, size, last modified date
- Remember last used directory for convenience
- Validation: ensure selected files exist and are readable

#### Element Selection Section (Set A vs Set B)
- **Set A (Current Model Elements):**
  - Tree view of element categories in current model
  - Multi-select checkboxes for categories (Structure, Walls, Floors, MEP, etc.)
  - Option to select all/none
  - Display element count for each category
  - Filter by: Category, Level, Workset, Phase
  - Option for "Current Selection" (use elements already selected in Revit)
  - Option for "Search Sets" (saved element filters)

- **Set B (External File Elements):**
  - Same tree view structure for selected external files
  - Categories loaded after file selection
  - Multi-select checkboxes for categories
  - Filter by: Category, Level, Workset (if applicable)
  - Combined view if multiple files selected

- **Quick Selection Presets:**
  - "Architecture vs Structure"
  - "Architecture vs MEP"
  - "Structure vs MEP"
  - "All vs All"
  - Custom (save user selections as preset)

### 3. Clash Detection Execution
- Use Revit API's clash detection capabilities
- Compare **selected elements from Set A** against **selected elements from Set B**
- Only check intersections between chosen categories (not entire models)
- Configurable clash tolerance (default: 0mm, configurable via settings)
- Progress indication during clash detection (show processed element count)
- Support for different clash types:
  - Hard clash (geometric intersection)
  - Clearance clash (elements within tolerance distance)
  - Duplicate clash (same element in multiple positions)
- Generate clash results with:
  - Clash ID
  - Element IDs involved (with categories)
  - Element names/descriptions
  - Clash location (XYZ coordinates)
  - Clash type (hard clash, clearance clash)
  - Severity level (based on overlap volume or clearance distance)
  - Element categories involved
  - Level information

### 4. Clash Report Generation
- Generate structured clash report in JSON format
- Include metadata:
  - Project information
  - Files involved in clash detection
  - Timestamp
  - Total clash count
  - Clash details (ID, elements, location, type)
- Optional HTML report for local viewing
- Report saved to temp location before upload

### 5. Server Synchronization
- Upload clash report to web application API
- Endpoint: `POST /api/clash-detection/report`
- Include project context (project ID, file metadata)
- Progress tracking during upload
- Success/failure notification
- Retry logic for failed uploads

### 6. Progress Dialog
- Real-time progress indication for:
  - Loading selected files
  - Running clash detection
  - Generating report
  - Uploading to server
- Cancellation support (allow user to abort operation)
- Detailed status messages at each step
- Error display with actionable messages

## User Experience

### User Personas
1. **BIM Coordinator**: Runs clash detection regularly, needs quick access to results
2. **Project Manager**: Reviews clash reports on web application, needs consolidated data
3. **Discipline Engineer**: Fixes clashes identified in reports

### Key User Flows

#### Flow 1: Run Clash Detection with Element Selection
1. User opens Revit project (e.g., Architecture model)
2. User clicks "Clash Detection" button
3. Clash Detection dialog appears with two sections
4. **File Selection:**
   - User browses and selects external files to clash against (e.g., MEP model)
   - Dialog loads element categories from selected files
5. **Element Selection:**
   - Set A (Current Model): User selects categories to check (e.g., Walls, Floors, Columns)
   - Set B (External Files): User selects categories to check against (e.g., Ducts, Pipes, Cable Trays)
   - OR: User clicks preset "Architecture vs MEP"
6. User adjusts clash tolerance if needed (default: 0mm)
7. User clicks "Run Clash Detection"
8. Progress dialog shows:
   - Loading files
   - Processing elements (e.g., "Checking 1,234 / 5,678 elements")
   - Generating report
   - Uploading to server
9. Success message: "Found 47 clashes between Walls and Ducts. Report uploaded."
10. User can view detailed report in web application

#### Flow 2: Error Handling
1. User clicks "Clash Detection" button
2. File selection dialog appears
3. User selects invalid/corrupted file
4. Validation error shown with specific issue
5. User corrects selection
6. Process continues normally

#### Flow 3: Cancellation
1. Clash detection running (progress dialog visible)
2. User clicks "Cancel" button
3. Confirmation dialog appears
4. User confirms cancellation
5. Operation aborts gracefully
6. Temporary files cleaned up
7. User returned to Revit without changes

### UI/UX Considerations
- Consistent styling with existing ProjectSelectionDialog and ProgressDialog
- Clear error messages with troubleshooting hints
- Responsive UI during long-running operations
- Keyboard shortcuts (Esc to cancel, Enter to confirm)
- Remember user preferences (last directory, tolerance settings)

## Technical Architecture

### System Components

#### 1. ClashDetectionCommand.cs (IExternalCommand)
- Entry point for clash detection feature
- Initialize clash detection workflow
- Handle exceptions and user cancellation

#### 2. Services/ClashDetectionService.cs
- Core clash detection logic
- Interface with Revit API clash detection
- Generate clash results data structure
- Calculate clash statistics

#### 3. Services/ClashReportService.cs
- Generate JSON clash report
- Generate HTML report (optional)
- Format clash data for API consumption
- Handle report file I/O

#### 4. UI/ClashDetectionDialog.xaml
- Combined file and element selection interface
- Multi-select file browser
- Element category tree view (Set A and Set B)
- Category filtering (Level, Workset, Phase)
- Quick selection presets
- Tolerance configuration
- File validation and preview

#### 5. Models/ElementSelectionSet.cs
- Data model for element selection criteria
- Properties: Categories, Levels, Worksets, Phases, ElementIds
- Used to define Set A and Set B for clash detection

#### 6. Models/ClashResult.cs
- Data model for individual clash
- Properties: ClashId, ElementIds, ElementNames, Location, Type, Severity, Categories
- Serialization support for JSON

#### 7. Models/ClashReport.cs
- Data model for complete clash report
- Includes metadata, file info, element selection criteria, clash results
- Serialization for API upload

### Data Models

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

### APIs and Integrations

#### Revit API Integration
- Use `RevitLinkInstance` to load external files
- Use `FilteredElementCollector` to get elements by category
- Filter by: `OfCategory()`, `OfLevel()`, `WhereElementIsNotElementType()`
- Use `ElementIntersectsElementFilter` for clash detection between selected elements
- Access element geometry via `GeometryElement`
- Calculate intersections using `Solid.BooleanOperations.Intersect()`
- Get category names via `Category.Name`
- Get element parameters for names and descriptions

#### Web Application API
- **Endpoint**: `POST /api/clash-detection/report`
- **Request Body**: ClashReport JSON
- **Response**: Report ID, success status
- **Authentication**: Use existing ApiService authentication

#### External Dependencies
- Autodesk.Revit.DB (Revit API)
- System.Text.Json (JSON serialization)
- Existing services: ApiService, AuthenticationService, ConfigManager

### Infrastructure Requirements
- Compatible with Revit 2025+ (.NET 8)
- Temp directory for report storage before upload
- Configuration storage for clash tolerance settings
- Logging infrastructure for debugging

## Development Roadmap

### Phase 1: MVP - Basic Clash Detection
**Goal**: Get a working clash detection feature that can detect clashes and display results locally

1. Create ClashDetectionCommand.cs with ribbon button registration
2. Implement basic FileSelectionDialog.xaml for single file selection
3. Implement ClashDetectionService.cs with basic clash detection logic
4. Create ClashResult and ClashReport data models
5. Generate JSON report and save locally
6. Display clash count in message box
7. Basic error handling

**MVP Output**: Users can select a file, run clash detection, and see clash count with local JSON report

### Phase 2: Enhanced UI and Multi-File Support
**Goal**: Improve user experience with better dialogs and multi-file clash detection

1. Enhance FileSelectionDialog with multi-select capability
2. Add file validation and preview
3. Implement ProgressDialog integration for clash detection
4. Add cancellation support
5. Display detailed clash statistics in UI
6. Add tolerance configuration panel

**Output**: Professional UI with multi-file support and progress tracking

### Phase 3: Server Synchronization
**Goal**: Integrate with web application API for report upload

1. Extend ApiService with clash report upload endpoint
2. Implement ClashReportService for server sync
3. Add authentication flow for clash API
4. Implement upload progress tracking
5. Add retry logic for failed uploads
6. Success/failure notifications

**Output**: Clash reports automatically uploaded to server after detection

### Phase 4: Advanced Features and Optimization
**Goal**: Add advanced clash detection features and optimize performance

1. Support for different clash types (hard, clearance, custom)
2. Element category filtering (Structure only, MEP only, etc.)
3. Clash severity calculation based on overlap volume
4. HTML report generation for local viewing
5. Performance optimization for large models
6. Batch clash detection (multiple file pairs)
7. Scheduled clash detection (auto-run on file save)

**Output**: Fully featured clash detection with advanced options

## Logical Dependency Chain

### Foundation (Build First)
1. **Data Models** (ClashResult, ClashReport) - Required by all other components
2. **ClashDetectionCommand** - Entry point, needed for testing
3. **Basic FileSelectionDialog** - Need UI to select files

### Core Functionality (Build Second)
4. **ClashDetectionService** - Core logic, builds on data models
5. **ClashReportService** - Report generation, uses data models
6. **Progress Dialog Integration** - UI feedback during operations

### Integration (Build Third)
7. **API Integration** - Server upload, extends ApiService
8. **Error Handling** - Comprehensive error management
9. **Configuration Management** - Settings for tolerance, etc.

### Polish (Build Last)
10. **Advanced Features** - Category filtering, severity calculation
11. **Performance Optimization** - Handle large models efficiently
12. **Documentation** - User guide, API documentation

### Quick Win Priority
- Get to visible results FAST: Phases 1-2 should be completed quickly to show working clash detection
- Server integration can come later (Phase 3), allowing users to see local results first
- Advanced features are nice-to-have enhancements (Phase 4)

## Risks and Mitigations

### Technical Challenges

**Risk**: Revit API clash detection performance with large models
- **Mitigation**: Implement progress feedback, add cancellation, optimize by filtering element categories
- **Mitigation**: Consider chunking large models into smaller clash detection batches

**Risk**: Loading external Revit files may cause memory issues
- **Mitigation**: Load files as links rather than full models, dispose properly after clash detection
- **Mitigation**: Implement file size warnings before loading

**Risk**: Clash detection accuracy depends on geometry quality
- **Mitigation**: Document limitations, provide tolerance configuration
- **Mitigation**: Validate geometry before clash detection

### MVP Scoping

**Risk**: Trying to build too many features at once
- **Mitigation**: Focus on Phase 1 MVP - basic clash detection with local results
- **Mitigation**: Get user feedback before adding server sync
- **Mitigation**: Defer advanced features to later phases

**Risk**: Integration with existing codebase may reveal conflicts
- **Mitigation**: Follow existing patterns (similar to SyncCommand structure)
- **Mitigation**: Reuse existing services (ApiService, AuthenticationService)
- **Mitigation**: Keep clash detection as separate command initially

### Resource Constraints

**Risk**: Complex Revit API learning curve for clash detection
- **Mitigation**: Research Revit API clash detection examples before implementation
- **Mitigation**: Start with simple element intersection checks
- **Mitigation**: Reference Autodesk documentation and community forums

**Risk**: Server API may need modifications to accept clash reports
- **Mitigation**: Define API contract early in Phase 1
- **Mitigation**: Work with backend team to prepare endpoints
- **Mitigation**: Have fallback to local report storage if server unavailable

## Appendix

### Research Findings

#### Revit API Clash Detection Approaches
1. **ElementIntersectsElementFilter**: Built-in filter for element intersections
2. **Solid.BooleanOperations**: Calculate geometric intersections
3. **RevitLinkInstance**: Load external files for comparison
4. **Navisworks API**: Alternative using Navisworks for more robust clash detection (future consideration)

#### Industry Standards
- BCF (BIM Collaboration Format): Standard for issue tracking
- Consider BCF export in future phases for better interoperability

### Technical Specifications

#### Supported File Formats
- Primary: .rvt (Revit files)
- Secondary: .nwc (Navisworks cache) - if Navisworks integration added
- Future: .ifc (Industry Foundation Classes)

#### Performance Targets
- File selection dialog: < 1 second to open
- Clash detection: ~1-5 minutes for typical models (10k-50k elements)
- Report generation: < 5 seconds
- Server upload: < 30 seconds for typical report size (~1-10MB)

#### Configuration Keys
```json
{
  "ClashDetection": {
    "DefaultTolerance": 0.0,
    "EnableCancellation": true,
    "GenerateHTMLReport": false,
    "MaxFileSizeMB": 500,
    "SupportedExtensions": [".rvt", ".nwc"],
    "AutoUploadToServer": true
  }
}
```
