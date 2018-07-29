### Issue
When running `fedpkg clone <PACKAGE_NAME>`, the error`Permission denied (publickey)` happens.

### Resolution

It needs runs:

~~~
kinit kenjiro@FEDORAPROJECT.ORG
~~~