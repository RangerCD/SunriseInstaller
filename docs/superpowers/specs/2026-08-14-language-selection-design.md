# Language Selection Feature Design

**Date**: 2026-08-14
**Status**: Approved

## Summary

Add a language dropdown to the Sunrise Installer UI that allows users to select which language depot to download alongside the common depot. The feature uses a simple string-based approach where language identifiers ("en", "cn") map directly to depot keys.

## Requirements

1. Add a language dropdown in the UI (ComboBox) with at least English and Chinese options
2. Reorganize depot structure to separate common and language-specific depots
3. When installing/repairing, download common depot + selected language depot
4. Persist language preference across sessions
5. Design should be extensible for future languages

## Design

### Data Model Changes

**AppConstants.cs**

Replace the current `DepotSpec[] Depots` array with a dictionary:

```csharp
public static readonly Dictionary<string, DepotSpec[]> Depots = new()
{
    ["common"] = new[] { new DepotSpec(1085661, 7180122903232116872) },
    ["lang_en"] = new[] { new DepotSpec(1085662, 2210332166360342287) },
    ["lang_cn"] = new[] { new DepotSpec(1085663, 1234567890123456789) }, // placeholder manifest ID
};
```

**Models.cs - UserPreferences**

Add language field to user preferences:

```csharp
public sealed class UserPreferences
{
    public string InstallDirectory { get; set; } = string.Empty;
    public string SteamUsername { get; set; } = string.Empty;
    public string Language { get; set; } = "en";  // New field
}
```

**No Language enum needed** - use strings directly ("en", "cn")

### UI Changes

**MainForm.cs**

Add language ComboBox field:

```csharp
private readonly ComboBox languageDropdown = new();
```

**MainForm.Layout.cs**

Add language dropdown to the Steam panel (BuildSteamPanel method):

- Add label: "Language"
- Add ComboBox with items: "English", "Chinese"
- Set default selection to "English"
- Position after Steam username field

### Business Logic Changes

**MainForm.cs**

- Initialize language dropdown with default selection
- Load language preference from UserPreferences
- Save language preference with other preferences
- Map UI selection to string value:
  - "English" → "en"
  - "Chinese" → "cn"

**Services/DepotDownloaderService.cs**

Modify `DownloadDepotsAsync` to:
1. Accept a language parameter (string)
2. Build depot list by combining:
   - `AppConstants.Depots["common"]`
   - `AppConstants.Depots["lang_" + language]`
3. Download all depots in the combined list

**Services/InstallCoordinator.cs**

Update methods to pass language through:
- `InstallAsync`: Accept language parameter, pass to `PrepareGameFilesAsync`
- `RepairAsync`: Accept language parameter, pass to `PrepareGameFilesAsync`
- `PrepareGameFilesAsync`: Accept language parameter, pass to `DownloadDepotsAsync`

### Data Flow

1. User selects language in UI ComboBox ("English" or "Chinese")
2. On install/repair, convert selection to string ("en" or "cn")
3. Coordinator builds depot list:
   - Always include: `Depots["common"]`
   - Add: `Depots["lang_" + language]`
4. DepotDownloader iterates through combined depots
5. Language preference saved to UserPreferences JSON

### Persistence

Language preference is saved in the UserPreferences JSON file alongside install directory and Steam username. Default is "en".

### Extensibility

To add a new language (e.g., Japanese):

1. Add depot entry: `Depots["lang_ja"] = new[] { new DepotSpec(depotId, manifestId) }`
2. Add ComboBox item: "Japanese"
3. Add mapping: "Japanese" → "ja"

No other code changes needed.

### Files to Modify

1. `src/SunriseInstaller/AppConstants.cs` - Change Depots array to dictionary
2. `src/SunriseInstaller/Models.cs` - Add Language to UserPreferences
3. `src/SunriseInstaller/MainForm.cs` - Add language dropdown field and logic
4. `src/SunriseInstaller/MainForm.Layout.cs` - Add language dropdown to UI
5. `src/SunriseInstaller/Services/DepotDownloaderService.cs` - Accept language parameter
6. `src/SunriseInstaller/Services/InstallCoordinator.cs` - Pass language through methods

### Error Handling

- Invalid language preference in saved file: default to "en"
- Missing depot entry for language: throw InstallerException with clear message
- No changes to existing error handling patterns

### Testing

Manual testing:
1. Verify dropdown appears in UI
2. Verify default selection is English
3. Test install with English selected
4. Test install with Chinese selected
5. Verify language preference persists across app restarts
6. Verify correct depots are downloaded for each language