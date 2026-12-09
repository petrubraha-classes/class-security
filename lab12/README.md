# SELinux

- **Kernel module:** backed into the Linux kernel.
  - policies not evaluated if DAC denies permission
  - decisions are cached
- **Access model:** mandatory access control, granted by a central authority.
- **Label (context):** carries four fields per object or subject.
  - user
  - role
  - type (domain): type for objects (processes, files), domain for subjects (processes)
  - security level
- **Modes:** enforcing, permissive, or disabled.
  - a single domain can have its own mode
- **Users:** a Linux user is mapped to an SELinux user.
  - a launched process inherits the user's permissions
  - SELinux user can't change after login
  - confined = user defined in SELinux
- **Security levels:** MLS (Multi-Level Security), MCS (Multi-Category Security).
