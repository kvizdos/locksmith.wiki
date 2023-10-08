# Launchpad Overview

The Launchpad serves as a facilitator, granting stakeholders effortless access to various project personas. Rather than burdening stakeholders with the responsibility of managing password files or recalling usernames and passwords, Locksmith introduces the Launchpad—a streamlined portal enabling stakeholders to "launch" into specific user profiles. This is accomplished without ever exposing them to the underlying passwords.

## Security Aspects of the Launchpad

By design, the Launchpad remains **deactivated** in default Locksmith configurations. Furthermore, Launchpad-related code is excluded from binaries unless expressly sanctioned during the build process. Detailed instructions on harnessing Launchpads are provided below.

**It's essential to understand the implications of the Launchpad:** Once activated, it inherently functions as a **role privilege escalator**. If your system offers elevated access privileges to administrators, it's imperative to utilize a secure staging environment hosted on a private server.
