# Using MACs

There are really two steps to getting started with MACs:
- Define your magic.MagicSigningPackage structure
- Create MACs

## Limitations of MACs: What They Should NOT Be Used For

MACs are primarily designed to grant limited-scope access within an application and **shouldn't typically be used to offer full access to an entire role's permission set**. In most scenarios, it's advisable to issue MACs with *constrained permissions*. Furthermore, it's beneficial to provide users with visual feedback, prompting them to log in for unrestricted access.

### Exceptions to Consider:

While MACs offer flexibility and can be adapted for various use cases, there are certain scenarios they might accommodate, even if they weren't explicitly designed for these purposes:

- Impersonations: In situations where an admin or another authorized individual needs to access a user's account for tasks like troubleshooting, MACs can serve as an effective tool. This approach allows for direct account access without requiring account password knowledge. Such activities should, however, be closely monitored, recorded, and typically performed with the explicit consent of the user.

- Sign In With Email: MACs can be advantageous for "Sign in with Email" functionalities. Users receive an email containing a MAC-based link, which, when clicked, grants them access to the application without needing a password. This method can enhance user experience by streamlining the login process, though it should be implemented with security precautions in place.

## Setting Up the Magic Signing Package

When configuring the Magic Signing Package, you have two options:

- Utilize the default provided `signing.SigningPackage{}`.
- Bring Your Own (BYO) package, ensuring it adheres to the following interface:

```
type SigningPackageInterface interface {
	Sign(input string) (string, error)
	Validate(input string, signature string) bool
	MarshalPrivate() (string, error)
}
```

### Using the Built-in Signing Package

For this demonstration, we'll employ the built-in Signing Package. If you don't already possess an ECDSA key, you'll need to generate one. Here's how you can do that:

```
func main() {
    pkg, _ := signing.CreateSigningPackage()
	marshaledPK, _ := pkg.MarshalPrivate()
	fmt.Println(marshaledPK)
}
```

### Supplying the ECDSA Key

Once you have generated or obtained your ECDSA key, you can supply it to your code. The example below shows a hard-coded method for demonstration purposes. However, for production applications, it's crucial to employ a more secure method for passing and storing this sensitive information:

```
func main() {
    sp, _ := signing.DecodePrivateKey("<Base64 ECDSA Private Key>")
    magic.MagicSigningPackage = &sp
}
```

With the key in place, simply specify the `magic.MagicSigningPackage` as demonstrated above, and you're ready to go!

## Creating MACs

Generating MACs is straightforward. In this example, we'll utilize a custom instance of LocksmithUser{}, specifying only the ID. Ensure the ID corresponds to the user for whom you're creating the MAC. Subsequently, simply provide an array delineating the permissions intended for the user and a Time-To-Live (TTL) value. **The ForUserID, AllowedPermissions, and TTL values must be set**

```
func main() {
    ...
    macID, err := users.LocksmithUser{
		ID: "41084e13-a40a-42e7-aac6-19cba36b1d68",
	}.CreateMagicAuthenticationCode(db, magic.MagicAuthenticationVariables{
		ForUserID: "41084e13-a40a-42e7-aac6-19cba36b1d68",
		AllowedPermissions: []string{
			"can.see.magic.view",
		},
		TTL: 5 * time.Minute,
	})
}
```

Once generated, you'll receive the `macID`. To access the designated page using this code, append `?magic=<macID>` to the URL in your browser.

### A note about Role Permissions

The `SecureEndpointMiddleware{}` is configured to grant users access based solely on the permissions outlined here. However, it's worth noting that the user's role name will be passed through if required.

### Prioritizing Logged-In Status over MACs

By default, the `SecureEndpointMiddleware{}` prioritizes any existing token cookie over the magic cookie. This means that users who are already logged in will maintain their existing functionalities without interruption. However, if you wish to give precedence to the magic cookie instead, you can adjust this behavior by setting `SecureEndpointMiddleware.PrioritizeMagic = true`. Please note that this action **will revoke** any permissions not explicitly specified in the cookie for the specified endpoint.

View the `main.go` file for a demonstration on the differences between the `PrioritizeMagic` setting, as it can come with unintended consequences if not used properly (however, it does let you "gate" pages to magic-only, if wanted- think promo's or password reset pages).

## Manually Expiring MACs

If you'd like to expire the MAC before the TTL ends, you have two options.
- If you already have access to `LocksmithUserInterface{}.Magics`, pass it to `magic.FilterActive()`
- If you need to expire without already having access, use `magic.ExpireOld()`

### Expiring with prior access to `.Magics`

When you already have access to a user's magic authentications through LocksmithUserInterface{}.Magics, you can efficiently manage and expire specific MACs. The ExpireMagics function showcased below demonstrates this process.

It takes three arguments:

- **forUserID**: The unique identifier for the user.
- **listOfExistingMagics**: The current list of MACs for the user.
- **deleteMacID**: The specific MAC ID you wish to expire (the MacID here is what the *user* gets access to).

The function works by filtering out the MAC you want to expire using the FilterActive method. If there's a change in the list of active MACs, the function updates the user's MAC list in the database.

This approach provides a targeted method to manually expire MACs without waiting for their TTL to end, ensuring enhanced control over user access.

```
func ExpireMagics(forUserID string, listOfExistingMagics []magic.MagicAuthentications, deleteMacID string) {
    active := make(chan MagicAuthentications)
	go FilterActive(active, listOfExistingMagics, deleteMacID)
	keep := <-active

	if len(keep) != len(listOfExistingMagics) {
		db.UpdateOne("users", map[string]interface{}{
			"id": forUserID,
		}, map[database.DatabaseUpdateActions]map[string]interface{}{
			database.SET: {
				"magic": keep.ToMap(),
			},
		})
	}
}
```

### Expiring WITHOUT prior access

Even if you lack direct access to a user's magic authentications via `LocksmithUserInterface{}.Magics`, you can still expire a specific MAC using the `magic.ExpireOld` function.

The function example below illustrates this capability. It necessitates three main arguments:

- **db**: An instance or reference to the database accessor where MACs are stored.
- **userID**: The unique identifier corresponding to the user of interest.
- **macID**: The specific MAC ID you intend to invalidate.

By executing the ExpireOld method asynchronously, you can swiftly target and invalidate a specified MAC for a user without needing to access their complete list of magic authentications.

```
func main() {
    db = <database.DatabaseAccessor type>
    userID = "<uid here>"
    macID = "<macid here>"
    go magic.ExpireOld(db, userID, macID)
}
```

This approach offers a streamlined mechanism to manage MACs, ensuring controlled access even when you don't have initial access to a user's complete magic authentication data.

## Recognizing Magic Status in the Front End

When working with routes that **do not prioritize Magic tokens**, you can ascertain if a user is accessing the route via a Magic token by utilizing the `authUser.IsMagic()` method.

Consider the following example:

```
type TestAppHandler struct{}

func (th TestAppHandler) ServeHTTP(w http.ResponseWriter, r *http.Request) {
	authUser := r.Context().Value("authUser").(users.LocksmithUserInterface)
	role, _ := authUser.GetRole()
	w.Write([]byte(fmt.Sprintf("%t - %s %s %d", authUser.IsMagic(), authUser.GetUsername(), role.Name, len(role.Permissions))))
}
```

### Behavioral Nuances:
- For routes that are set to prioritize Magic tokens but are still accessible to non-magic users: If a magic token is present (regardless of whether they're logged in), `authUser.IsMagic()` will return TRUE.
- Conversely, for routes that do not prioritize Magic tokens: If a user is both logged in and possesses a magic token, `authUser.IsMagic()` will return FALSE.
- If a user only has the magic token, `authUser.IsMagic()` will be TRUE, regardless of prioritization.
    - On "mixed use" pages (where magic + regular logins can access a non-magic-prioritized route), this is helpful to display a dialogue that they should login if they don't want to be restricted.

Play around with the `main.go` example file! There are a few nuances to this, so it's best to play around with it to learn.
