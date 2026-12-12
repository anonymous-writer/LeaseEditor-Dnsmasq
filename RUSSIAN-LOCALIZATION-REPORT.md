# Russian localization update

## Changes
- Added Russian (`ru`, Русский) to the language selector.
- Added Russian translations for the main interface, table actions, tooltips, and confirmation/prompt dialogs.
- Localized the unassigned-group label, duplicate-entry messages, dnsmasq restart prompts/status, last-updated timestamp, theme accessibility label, and version footer.
- Updated the main README and Docker Hub README to list Russian as a supported interface language.
- Preserved German, English, and Spanish translations and the existing saved language preference mechanism.

## Validation
- JavaScript syntax: `node --check static/app.js` passed.
- Go tests, vet, and build passed with a temporary local `go 1.23` directive because Go 1.27 could not be downloaded in this environment. The original `go.mod` was restored and still declares Go 1.27.
- A full browser-based visual test and Docker image build were not performed.
