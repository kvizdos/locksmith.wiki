# Magic Authentication Codes (MACs)

In the context of web and application authentication, Magic Authentication Codes (distinct from Message Authentication Codes) serve as a pivotal tool to ensure a smooth user experience. These codes allow users to seamlessly access specific parts of an application, usually after receiving a notification, without the need for traditional login mechanisms.

## Using MACs

[View the How-To Guide](./Using-MACs.md)

## Structure of MACs:

Magic Authentication Codes comprise four essential components:

- **User ID**: A unique identifier for the user. This can often map directly to a specific user in the system.
- **MAC Code**: This is the primary entropy source and the core of the Magic Authentication Code. It's a randomly generated sequence that, when combined with the other components, grants a user access.
- **Expiration Date**: A timestamp indicating the validity period of the MAC. After this date, the code should no longer grant access, ensuring that the temporary access it provides is time-bound.
- **Signature**: To guarantee the integrity and authenticity of the MAC, a signature is appended, typically using ECDSA P256.
Security Considerations:

While MACs offer a blend of convenience and security, it's crucial to be aware of their limitations:

- The primary source of unpredictability in a MAC lies in its code. The other parts, such as the User ID and Expiration Date, can be deduced or guessed.
- Since the User ID and Expiration Date are not sources of entropy, they shouldn't be solely relied upon for security. Instead, the randomness and uniqueness of the MAC Code are paramount.
- MACs, like other authentication mechanisms, should be protected against potential attacks such as brute force attempts or replay attacks. Properly managing and validating the expiration dates and signatures is essential in this regard.
- Implementing MACs with the above considerations ensures users enjoy quick access without compromising the security integrity of the application.

## Possible Use Cases

Get inspired! These are pretty versatile and can be used for a wide range of things:

- **Password Resets**: Instead of answering security questions or waiting for support, users can click a link with an embedded MAC to instantly reset their passwords.
- **Email Verification**: After signing up for a service, users can confirm their email address by clicking on a link with a MAC, ensuring they control the given email address.
- **Two-factor Authentication**: In addition to a password, users can be sent a MAC to their registered email or phone number as a second layer of authentication.
- **Promotional Access**: Give limited-time access to premium features or content of an application or platform as a promotion using a MAC.
- **Notification Actions**: When users receive notifications about events or updates, a MAC can be embedded in action buttons, letting users instantly access the relevant part of the app without logging in.
- **Event Access**: For online events or webinars, distribute MACs to grant attendees timed access to the virtual venue.
- **Secure Downloads**: Allow users to download exclusive or paid digital content using a MAC as a one-time access code.
- **Feedback Collection**: Grant access to feedback forms post-purchase or service, ensuring only those who made a transaction can review.
- **Emergency User Impersonation by Admins**: In situations where direct user troubleshooting is challenging, a MAC can facilitate administrators to temporarily impersonate a user's account. This helps in real-time problem diagnosis and resolution. While not a built-in feature, applications can be adapted to enable such capabilities. *Any impersonation must be done with user consent, be strictly time-limited, and actions should be comprehensively logged to ensure transparency and trust.*
- Whatever else you think of!
