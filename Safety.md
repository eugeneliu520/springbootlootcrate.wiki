LootCrate use javax.security.auth.Subject to control security temporarily .
here is an example:
```java
public static void main(String[] args) {
        Subject subject = new Subject();

        // add Principal
        Principal user = new UserPrincipal("JohnDoe");
        Set<Principal> principals = new HashSet<>();
        principals.add(user);
        subject.getPrincipals().addAll(principals);

        // add Permission
        Set<Permission> permissions = new HashSet<>();
        permissions.add(new FilePermission("/path/to/your/file.txt","read"));//AllPermission()
        subject.getPublicCredentials().addAll(permissions);

        // use AccessController check
        AccessController.doPrivileged((PrivilegedAction<Void>) () -> {
            System.out.println("Executing privileged code...");
            return null;
        }, subject);
    }
```
permissions will be added when business context was loaded.So there is a file named AuthConfig.xml userd to describe permissions.