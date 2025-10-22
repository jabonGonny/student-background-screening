# Student Background Screening

Verification platform with application processing, reference checking, criminal history review, and comprehensive reporting for student screening service providers.

**System Components:**
- Application submission with automatic timestamp and status tracking
- Reference verification workflow tracking contact validation and response collection
- Criminal history reviews with jurisdiction tracking and clear status flags
- Comprehensive verification reports aggregating all screening components

Applications get submitted with a unique ID that prevents duplicate processing. Reference checks and criminal reviews both validate application existence before creating records. The system tracks verification dates using block height for immutable timestamps.

Verification reports pull together reference counts and criminal check totals, assigning an overall status and approval decision. Report generation atomically updates the application status and marks review as completed.
