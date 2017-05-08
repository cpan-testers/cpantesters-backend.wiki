This wiki documents the operational support for the CPAN Testers backend.

## Legacy Backend

The legacy backend is currently being developed from [the old/ directory in the repository](https://github.com/cpan-testers/cpantesters-backend/tree/master/old#cpan-testers-legacy-backend).

* [[Generate]] - Generate test summary report rows from incoming Metabase test report documents
* [[Uploads]] - Keep track of uploads to CPAN in a MySQL table
* [[Release]] - Roll up test report details into per-release summaries
* [[Stats]] - Generate statistics about the CPAN Testers reports
* [[Mailer]] - E-mail reports according to the user's preferences

## New Backend

No new backend processes have been developed yet.