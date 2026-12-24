# Roles and Permissions

## Roles

Only `admin` and `media_user` in MVP.

  Capability                         Admin   Media User
  -------------------------------- ------- ------------
  View shared media                    Yes          Yes
  Upload                               Yes          Yes
  Edit metadata                        Yes          Yes
  Delete non-protected media           Yes          Yes
  Delete protected media               Yes           No
  Set/unset Protected                  Yes           No
  View/manage shared collections       Yes          Yes
  Manage users                         Yes           No
  Change system settings               Yes           No
  View all activity logs               Yes           No
  View own logs                        Yes          Yes
  View Trash                           Yes           No
  Restore                              Yes           No
  Permanently delete                   Yes           No

## Rules

All authenticated users see shared media and collections. Uploader ID is
audit attribution, not ownership isolation. Media user may delete
another user's non-protected media. `is_protected` is decisive for
media-user deletion. It does not control public file visibility or URL access. Public media URLs work without authentication for anyone who has the URL.

Use Laravel Policies/Gates and test direct HTTP requests. Suggested
policy methods: `viewAny`, `view`, `create`, `update`, `delete`,
`restore`, `forceDelete`, `protect`.

Soft-deleted records remain recoverable by admin. Only admin can restore
or force-delete. Never rely only on hiding frontend buttons.
