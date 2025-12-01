# Icons for Clash Detection Button

## Required Icon Files

The clash detection button requires two icon files:

1. **clash_icon_32x32.png** - Large icon (32x32 pixels)
2. **clash_icon_16x16.png** - Small icon (16x16 pixels)

## Icon Design Guidelines

### Recommended Design
- Use a red/orange warning triangle or exclamation mark
- Incorporate two overlapping shapes to represent clash/conflict
- Clear and recognizable at both sizes
- Transparent background (PNG format)
- Consistent style with existing sync icons

### Option 1: Warning Triangle
```
    ⚠️
  (Simple warning triangle with exclamation mark)
```

### Option 2: Overlapping Shapes
```
  ┌───┐
  │   ├───┐
  └───┤   │
      └───┘
  (Two overlapping squares representing clash)
```

### Option 3: Collision Symbol
```
    ◄ ►
  (Two arrows pointing at each other)
```

## How to Create Icons

### Using Free Online Tools
1. **Favicon.io** - https://favicon.io/
   - Create simple icon with text or emoji
   - Download as PNG
   - Resize to 32x32 and 16x16

2. **Canva** - https://www.canva.com/
   - Create custom icon design
   - Export as PNG
   - Resize to required dimensions

3. **GIMP** (Free Desktop App)
   - Create new image (32x32 or 16x16)
   - Design icon
   - Export as PNG with transparency

### Using Emoji as Quick Start
For quick testing, you can use these emojis:
- ⚠️ Warning sign
- ⛔ No entry
- 🔴 Red circle
- ❌ X mark
- 💥 Collision

Convert emoji to PNG using online tools like:
- https://emoji.gg/
- https://getemoji.com/

### Using Stock Icons
Free icon resources:
- **Icons8** - https://icons8.com/ (search for "warning" or "collision")
- **Flaticon** - https://www.flaticon.com/
- **Material Design Icons** - https://materialdesignicons.com/
- **Font Awesome** - https://fontawesome.com/

Search terms: "warning", "error", "collision", "clash", "alert", "danger"

## Icon Specifications

### clash_icon_32x32.png
- **Size:** 32x32 pixels
- **Format:** PNG with transparency
- **Color:** Red (#FF0000) or Orange (#FF6600)
- **Background:** Transparent
- **DPI:** 96 DPI (standard)

### clash_icon_16x16.png
- **Size:** 16x16 pixels
- **Format:** PNG with transparency
- **Color:** Same as 32x32 version
- **Background:** Transparent
- **DPI:** 96 DPI (standard)
- **Note:** Simplified version of 32x32 icon if needed

## Installation

Once you have the icon files:

1. Place both PNG files in this directory:
   ```
   RevitWebAppSync/RevitWebAppSync/Resources/
   ```

2. In Visual Studio:
   - Right-click each icon file
   - Properties
   - Build Action: "Embedded Resource" or "Content"
   - Copy to Output Directory: "Copy if newer"

3. Rebuild the project

4. The icons will automatically load when the add-in starts

## Fallback Behavior

If icon files are not found:
- The ribbon button will still appear
- Revit will use its default button icon
- Functionality is not affected
- No errors will be thrown

## Testing

To verify icons are loading:
1. Build and install the add-in
2. Open Revit
3. Check the "Web App Sync" ribbon tab
4. Look for the "Clash Detection" button
5. Icons should appear next to the button text

If icons don't appear:
- Check file paths are correct
- Verify files are copied to output directory
- Check file names match exactly (case-sensitive on some systems)
- Rebuild the project

## Example: Quick Icon Creation with PowerShell

If you have PowerShell and .NET, you can create simple placeholder icons:

```powershell
# This creates a simple red square as placeholder
Add-Type -AssemblyName System.Drawing

$bmp32 = New-Object System.Drawing.Bitmap(32, 32)
$graphics32 = [System.Drawing.Graphics]::FromImage($bmp32)
$graphics32.Clear([System.Drawing.Color]::Transparent)
$graphics32.FillRectangle([System.Drawing.Brushes]::Red, 4, 4, 24, 24)
$bmp32.Save("clash_icon_32x32.png", [System.Drawing.Imaging.ImageFormat]::Png)

$bmp16 = New-Object System.Drawing.Bitmap(16, 16)
$graphics16 = [System.Drawing.Graphics]::FromImage($bmp16)
$graphics16.Clear([System.Drawing.Color]::Transparent)
$graphics16.FillRectangle([System.Drawing.Brushes]::Red, 2, 2, 12, 12)
$bmp16.Save("clash_icon_16x16.png", [System.Drawing.Imaging.ImageFormat]::Png)
```

## Notes

- Icons are optional for testing
- The add-in will work without icons
- Professional icons can be added later
- Icons should match your organization's branding
