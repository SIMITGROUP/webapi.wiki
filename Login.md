Simbiz break transaction into different organization, to authenticate user from API, beside module and action, you need to parallel submit uid, secret, and org 3 parameter.

http(s)://simbiz_system_url/api.php?action=login&module=system&uid=__username__&secret=__secret__&org=__ORG__

Which is:
user = user name in simbiz
secret = secret key generated in simbiz
org = Valid organization code in simbiz, which current user have authority to access.

The authenticate result as something below:

`{"status":"OK","msg":"Authenticated successfully","token":"simit_xxxxxxxxx-xxxx","expireddate":"2028-11-07 09:48:50"}`