This program will be using a very simple system of versioning. Since I can't really be bothered to change the versioning all the bloody time for every single update, I'll only be keeping track of the major updates — these are defined entirely by the any changes in the configuration file's structure. As long as there are no changes in the configuration file, then there are no changes in the version number, since they are all compatible.

This is a list of the configuration files and the form in which they are stored:

1. Headers, a versioning label, `client_key`, `secret_key`, `telegram_id`, `recruitmentFlag`, and recipients.
2. Due to the introduction of the `->` modifier, this version is not backwards compatible with `1`.
3. This version is fully compatible with version `2`.