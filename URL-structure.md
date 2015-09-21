```
<filtr> - organized list of attributes
<slug> - alphanumeric words with dashes instead of spaces
<id> - numeric ID of entity
<hash>
```

## General
```
/contact - contact form to site owner/admin
/login - redirect to /users/login
/logout - redirect to /users/logout
/register - redirect to /users/register
/password-reset - redirect to /users/password-reset
```

## Users
```
/users - list of registered users
/users/<filtr> - list of filtered users
/users/register - user register form
/users/login - user login form
/users/logout - url for proper logout
/users/password-reset - form for resetting password
/users/password-reset/<hash> - <hash> is identifier automatically constructed for a link for recovering password sent on specified e-mail
/users/<slug>-<ID> - user view page
/users/<slug>-<ID>/contact - contact form to user
```

## Current user
```
/me - user view page of logged in user
/me/edit - edit form of logged in user
/me/settings settings form of logged in user
```

## Organizations
```
/organizations
/organizations/<filtr>
/organizations/create
/organizations/<slug>-<ID>
/organizations/<slug>-<ID>/edit
/organizations/<slug>-<ID>/contact
```

## Offers
```
/offers
/offers/<filtr>
/offers/create
/offers/<slug>-<ID>
/offers/<slug>-<ID>/edit
/offers/<slug>-<ID>/join
/offers/<slug>-<ID>/contact
```

## Uneditable hardcoded pages
```
/pages/<slug>
```

## Site news
```
/news
/news/<filtr>
/news/create
/news/<slug>-<ID>
/news/<slug>-<ID>/edit
```

## Stories
```
/stories/<slug>-<ID>
/stories/<slug>-<ID>/edit
```
