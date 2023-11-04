add ", timezone" to import:
`from datetime import datetime, timezone`

replace: `datetime.utcnow()` with: `datetime.now(tz=timezone.utc)`


