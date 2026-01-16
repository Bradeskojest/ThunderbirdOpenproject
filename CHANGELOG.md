# Changelog

All notable changes to the Thunderbird OpenProject extension will be documented in this file.

## [0.6] - 2026-01-16

### Fixed
- **OpenProject Compatibility**: Removed hardcoded category ID that was causing failures with latest OpenProject versions
  - Category is now optional and only included if configured in settings
  - Fixes work package creation errors for OpenProject instances without the hardcoded category ID
- **Better Error Messages**: Improved error handling to show specific error messages from OpenProject API
  - Users now see detailed error messages instead of generic "Adding Task failed..." message
  - Error details are logged to console for debugging

### Changed
- **Thunderbird Version Support**: Updated maximum supported Thunderbird version from 102.* to 138.*
  - Plugin now supports latest Thunderbird versions (currently 128+)
- **API Error Handling**: Enhanced error response parsing to extract meaningful error details from OpenProject API responses

### Technical Details
- Removed hardcoded reference to `/api/v3/categories/3` ("From email")
- Added `loadDefaultCategory()` function for future category configuration support
- Improved `doRequest()` to parse and return error details from failed API responses
- Enhanced `addTaskFromMessage()` to display specific error messages from OpenProject API

## [0.5] - Previous Version

### Added
- Added `<all_urls>` permission to avoid CORS issues
- Permission to avoid CORS issue

### Fixed
- Code cleanup (comments mainly)
- Fixed race-condition in api_utils.js:doRequest
- Removed the Experiment API calls and support for msgurls
- Fixed bug in showing dependencies in projects (child projects)
- Sorted projects and users by name

### Changed
- Moved from Thunderbird-Todoist to Thunderbird-OpenProject
- Updated icons
- Changed the available settings
