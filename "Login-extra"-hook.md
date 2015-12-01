The hook consists of 2 snippets.

**1. GAxLoginHook:** is a pre-hook for Login extra

Usage:
```
[[!Login? &preHooks=`GAxLoginHook`]]
```
Add to your "loginTpl", just below password part
```
<label class="loginUsernameLabel">[[%gax.authkey? &namespace=`GoogleAuthenticatorX`]]
     <input class="loginUsername" type="text" name="token" />
</label>
```

**2. GAxUserQRcode:** is a snippet to retrieve user qrCode

Usage:
```
[[!GAxUserQRcode]]

[[+qrCode:notempty=`<img src="[[+qrCode]]" height="200" width="200" />`]]
```
Properties:
* userID: default to current user.
* toPlaceholder: default "qrCode"