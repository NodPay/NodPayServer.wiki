API Reference 

## Authentication API 

* [/auth/login](#login)
* [/auth/signup](#signup)
* [/auth/change-password](#change-password)
* [/auth/update-profile-pic](#update-profile-pic)
* [/auth/profile-pic](#profile-pic)
* [/auth/search-query](#search-query)
* [/auth/is-friend](#is-friend)
* [/auth/all-friends](#all-friends)
* [/auth/add-friend](#add-friend)
* [/auth/handle-friend-request](#handle-friend-request)


### login
**/auth/login/**

***

Description 

This starts and handles a user login session.
Creates a token for the active user and the token remains active for 1 day(s). 

URL Structure

```
https://spotme.com/auth/login
```
> Handled from the SpotMe.com URL directly

Method

```
POST
```
Example

```
 https://spotme.com/auth/login?email=<email>&password=<password>
```
Parameters 
* **email** _String_ The User's email address. 
* **password** _String_ The User's password.

Returns
```json
{
    "message": "Successfully logged in the user!",
    "token": "Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiI2MDg1YWFiMzI1M2Q2MjQ3NGJjNTlhMDEiLCJpYXQiOjE2MTkzNzI4OTM5NTIsImV4cCI6MTYxOTM3Mjk4MDM1Mn0.rHyQyn4FbvwA3bHlWx5jjV0Ew1zzEoc39uDbcju0vqIsInmXLuZOTwtJ6tVJjk0AUBQNbk4wpr7NqLGsdbBAKCYkMpBTyvPdmFm2fXF2mOj-50PxT0HITE4T8VeJMMwwrWM2zl7Ll8NMXtTMwBcKndr4A88tkOE0GyQOxxA0iZ4G2hAZ6UNTl_XiyHt6bMMkLgFVV1Wq9NzvdFMoZd60UFoGzGb8btIjr-bL1LwCr6xGuRPJuhxuc2Hqn0Rjb39sDX2hssHvr9Qx6EFhEin0NyjM_sY4ii0UMkbHHA-C3zMsAuLZuvzH8Wj-UKTLMoS1lxJvMQD_ijiSnmgsdkGiyVkBaVOw1KCDvaBfKbj0mefuu7ShQnWyDiBbdeLWtvTGdWUB9N4ZjiuuyYDIST3clffAIckcJmPngcKResMiILqUutwpzDs7WjPQn9EfpI_stiD8MnI5x2T7Si6fKOkapOXp_WwOJ8_nCaZd_st3ghJCtQ3hDGdUaCVlOLGgkOGXbXZfbpd7pVTW6aiCBw8obHnwe-VXSxM4kh7_j8ZAc__PknmI6RYLIWWAFtGh-F5_jZHaThN8dY6BWe1962m_v865zg_pCQkcllLiJBuJSmYeBuICm-YqjbMLahs3HJgzo1M5cqNXALFvQgl0WL4RvucqEtrtYX5SyHgWi9mj9GY",
    "expiresIn": "1d",
    "user": {
        "id": "6085aab3253d62474bc59a01",
        "name": "awais",
        "username": "awais",
        "email": "email@gmail.com",
        "balance": 0,
        "img": ""
    }
}
```
 
Errors

```json
{
    "message": "Incorrect username or password! Please try again."
}
```
***

### Signup
**/auth/signup**

***

```
{
    "message": "Successfully signed up the user!",
    "token": "Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiI2MDg1YWFiMzI1M2Q2MjQ3NGJjNTlhMDEiLCJpYXQiOjE2MTkzNzI3MjMxMDIsImV4cCI6MTYxOTM3MjgwOTUwMn0.mL7HH9Wt1UEVV4MTzdj7R5-DwSAgZz2zPxdB3SSwieJPc-bEBqkscdRGlOl-vOCiDlRTRYE2HHOICPfLQ038xu_bJpsrnR2mceaHAOvHYfOXexKHcmEkQ9vSJgCRkBpUOp8PVoQokqAtcmRGHFoiIsHXCMOMBsNt0fMPs3j_XHTJsu00omta1pEfKEPkIdqAeYh0yy5XVuvwQ_n4KJF48MPhPW8niN4XN9TKHKG3CBtdX-GQ7wivaCZbrfNznnFOK4hRR8g9B-xgGEA1i4MhLdFz8-wNht5QZCUMb2Ojqc1RjsCvcjBijV6Rv6c7wLYndXdlw4CRRG-922Ndnbfz113XvFBfhcf7iPFvUssN8JLASFRY4pANO630QUvjabFosE_lKsNLyPiGqir7GdBtbSkHV73kDTNN3ChCeHOHdMtBBd70YR4Jgqs4sKoCffPj-mlB7YFZUGe_IyAs2HJ48lx35ZkarOdpTFa3h1go_L9zXAShKNzx8PSCBPRR5TWnnFFTDLfgrCnNXDNgAOavA1_Z8nJ_b1A-UPZov9v3Zledq-A6fdtFkijzZeFE1lGyfBi4OVWDsAHE0f5IRTNZnpU78Z1e9kUmjpqXoFmOEOv7YCMNgLp0qVCYV18UW7YqOOieRhCPYw4JGXsB_dwCKbqb5ivktIZC8gwT_Ee3D4s",
    "expiresIn": "1d",
    "user": {
        "id": "6085aab3253d62474bc59a01",
        "name": "awais",
        "username": "awais",
        "email": "email@gmail.com",
        "balance": 0,
        "img": ""
    }
}
```

***
### Change Password
**/auth/change-password**

***
Description 

This starts and handles a user login session.
Creates a token for the active user and the token remains active for 1 day(s). 

URL Structure

```
https://spotme.com/auth/login
```
> Handled from the SpotMe.com URL directly

Method

```
POST
```
Example

```
 https://spotme.com/auth/login?email=<email>&password=<password>
```

Returns
```json
{
    "message": "Successfully logged in the user!",
    "token": "<TOKEN>",
    "expiresIn": "1d",
    "user": {
        "id": "<ID>",
        "name": "awais",
        "username": "awais",
        "email": "email@gmail.com",
        "balance": 0,
        "img": ""
    }
}
```
 
Errors

```json
{
    "message": "Incorrect username or password! Please try again."
}
```
***

### Update Profile Pic
**/auth/update-profile-pic/**
***

Description 

This starts and handles a user login session.
Creates a token for the active user and the token remains active for 1 day(s). 

URL Structure

```
https://spotme.com/auth/login
```
> Handled from the SpotMe.com URL directly

Method

```
POST
```
Example

```
 https://spotme.com/auth/login?email=<email>&password=<password>
```

Returns
```json
{
    "message": "Successfully logged in the user!",
    "token": "Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiI2MDg1YWFiMzI1M2Q2MjQ3NGJjNTlhMDEiLCJpYXQiOjE2MTkzNzI4OTM5NTIsImV4cCI6MTYxOTM3Mjk4MDM1Mn0.rHyQyn4FbvwA3bHlWx5jjV0Ew1zzEoc39uDbcju0vqIsInmXLuZOTwtJ6tVJjk0AUBQNbk4wpr7NqLGsdbBAKCYkMpBTyvPdmFm2fXF2mOj-50PxT0HITE4T8VeJMMwwrWM2zl7Ll8NMXtTMwBcKndr4A88tkOE0GyQOxxA0iZ4G2hAZ6UNTl_XiyHt6bMMkLgFVV1Wq9NzvdFMoZd60UFoGzGb8btIjr-bL1LwCr6xGuRPJuhxuc2Hqn0Rjb39sDX2hssHvr9Qx6EFhEin0NyjM_sY4ii0UMkbHHA-C3zMsAuLZuvzH8Wj-UKTLMoS1lxJvMQD_ijiSnmgsdkGiyVkBaVOw1KCDvaBfKbj0mefuu7ShQnWyDiBbdeLWtvTGdWUB9N4ZjiuuyYDIST3clffAIckcJmPngcKResMiILqUutwpzDs7WjPQn9EfpI_stiD8MnI5x2T7Si6fKOkapOXp_WwOJ8_nCaZd_st3ghJCtQ3hDGdUaCVlOLGgkOGXbXZfbpd7pVTW6aiCBw8obHnwe-VXSxM4kh7_j8ZAc__PknmI6RYLIWWAFtGh-F5_jZHaThN8dY6BWe1962m_v865zg_pCQkcllLiJBuJSmYeBuICm-YqjbMLahs3HJgzo1M5cqNXALFvQgl0WL4RvucqEtrtYX5SyHgWi9mj9GY",
    "expiresIn": "1d",
    "user": {
        "id": "6085aab3253d62474bc59a01",
        "name": "awais",
        "username": "awais",
        "email": "email@gmail.com",
        "balance": 0,
        "img": ""
    }
}
```
 
Errors

```json
{
    "message": "Incorrect username or password! Please try again."
}
```
***

### Profile Pic
**/auth/profile-pic/**
***

Description 

This starts and handles a user login session.
Creates a token for the active user and the token remains active for 1 day(s). 

URL Structure

```
https://spotme.com/auth/login
```
> Handled from the SpotMe.com URL directly

Method

```
POST
```
Example

```
 https://spotme.com/auth/login?email=<email>&password=<password>
```

Returns
```json
{
    "message": "Successfully logged in the user!",
    "token": "Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiI2MDg1YWFiMzI1M2Q2MjQ3NGJjNTlhMDEiLCJpYXQiOjE2MTkzNzI4OTM5NTIsImV4cCI6MTYxOTM3Mjk4MDM1Mn0.rHyQyn4FbvwA3bHlWx5jjV0Ew1zzEoc39uDbcju0vqIsInmXLuZOTwtJ6tVJjk0AUBQNbk4wpr7NqLGsdbBAKCYkMpBTyvPdmFm2fXF2mOj-50PxT0HITE4T8VeJMMwwrWM2zl7Ll8NMXtTMwBcKndr4A88tkOE0GyQOxxA0iZ4G2hAZ6UNTl_XiyHt6bMMkLgFVV1Wq9NzvdFMoZd60UFoGzGb8btIjr-bL1LwCr6xGuRPJuhxuc2Hqn0Rjb39sDX2hssHvr9Qx6EFhEin0NyjM_sY4ii0UMkbHHA-C3zMsAuLZuvzH8Wj-UKTLMoS1lxJvMQD_ijiSnmgsdkGiyVkBaVOw1KCDvaBfKbj0mefuu7ShQnWyDiBbdeLWtvTGdWUB9N4ZjiuuyYDIST3clffAIckcJmPngcKResMiILqUutwpzDs7WjPQn9EfpI_stiD8MnI5x2T7Si6fKOkapOXp_WwOJ8_nCaZd_st3ghJCtQ3hDGdUaCVlOLGgkOGXbXZfbpd7pVTW6aiCBw8obHnwe-VXSxM4kh7_j8ZAc__PknmI6RYLIWWAFtGh-F5_jZHaThN8dY6BWe1962m_v865zg_pCQkcllLiJBuJSmYeBuICm-YqjbMLahs3HJgzo1M5cqNXALFvQgl0WL4RvucqEtrtYX5SyHgWi9mj9GY",
    "expiresIn": "1d",
    "user": {
        "id": "6085aab3253d62474bc59a01",
        "name": "awais",
        "username": "awais",
        "email": "email@gmail.com",
        "balance": 0,
        "img": ""
    }
}
```
 
Errors

```json
{
    "message": "Incorrect username or password! Please try again."
}
```

***
### Search Query
**/auth/search-query/**
***

Description 

This starts and handles a user login session.
Creates a token for the active user and the token remains active for 1 day(s). 

URL Structure

```
https://spotme.com/auth/login
```
> Handled from the SpotMe.com URL directly

Method

```
POST
```
Example

```
 https://spotme.com/auth/login?email=<email>&password=<password>
```

Returns
```json
{
    "message": "Successfully logged in the user!",
    "token": "Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiI2MDg1YWFiMzI1M2Q2MjQ3NGJjNTlhMDEiLCJpYXQiOjE2MTkzNzI4OTM5NTIsImV4cCI6MTYxOTM3Mjk4MDM1Mn0.rHyQyn4FbvwA3bHlWx5jjV0Ew1zzEoc39uDbcju0vqIsInmXLuZOTwtJ6tVJjk0AUBQNbk4wpr7NqLGsdbBAKCYkMpBTyvPdmFm2fXF2mOj-50PxT0HITE4T8VeJMMwwrWM2zl7Ll8NMXtTMwBcKndr4A88tkOE0GyQOxxA0iZ4G2hAZ6UNTl_XiyHt6bMMkLgFVV1Wq9NzvdFMoZd60UFoGzGb8btIjr-bL1LwCr6xGuRPJuhxuc2Hqn0Rjb39sDX2hssHvr9Qx6EFhEin0NyjM_sY4ii0UMkbHHA-C3zMsAuLZuvzH8Wj-UKTLMoS1lxJvMQD_ijiSnmgsdkGiyVkBaVOw1KCDvaBfKbj0mefuu7ShQnWyDiBbdeLWtvTGdWUB9N4ZjiuuyYDIST3clffAIckcJmPngcKResMiILqUutwpzDs7WjPQn9EfpI_stiD8MnI5x2T7Si6fKOkapOXp_WwOJ8_nCaZd_st3ghJCtQ3hDGdUaCVlOLGgkOGXbXZfbpd7pVTW6aiCBw8obHnwe-VXSxM4kh7_j8ZAc__PknmI6RYLIWWAFtGh-F5_jZHaThN8dY6BWe1962m_v865zg_pCQkcllLiJBuJSmYeBuICm-YqjbMLahs3HJgzo1M5cqNXALFvQgl0WL4RvucqEtrtYX5SyHgWi9mj9GY",
    "expiresIn": "1d",
    "user": {
        "id": "6085aab3253d62474bc59a01",
        "name": "awais",
        "username": "awais",
        "email": "email@gmail.com",
        "balance": 0,
        "img": ""
    }
}
```
 
Errors

```json
{
    "message": "Incorrect username or password! Please try again."
}
```

***
### Is Friend
**/auth/is-friend/**
***

Description 

This starts and handles a user login session.
Creates a token for the active user and the token remains active for 1 day(s). 

URL Structure

```
https://spotme.com/auth/login
```
> Handled from the SpotMe.com URL directly

Method

```
POST
```
Example

```
 https://spotme.com/auth/login?email=<email>&password=<password>
```

Returns
```json
{
    "message": "Successfully logged in the user!",
    "token": "Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiI2MDg1YWFiMzI1M2Q2MjQ3NGJjNTlhMDEiLCJpYXQiOjE2MTkzNzI4OTM5NTIsImV4cCI6MTYxOTM3Mjk4MDM1Mn0.rHyQyn4FbvwA3bHlWx5jjV0Ew1zzEoc39uDbcju0vqIsInmXLuZOTwtJ6tVJjk0AUBQNbk4wpr7NqLGsdbBAKCYkMpBTyvPdmFm2fXF2mOj-50PxT0HITE4T8VeJMMwwrWM2zl7Ll8NMXtTMwBcKndr4A88tkOE0GyQOxxA0iZ4G2hAZ6UNTl_XiyHt6bMMkLgFVV1Wq9NzvdFMoZd60UFoGzGb8btIjr-bL1LwCr6xGuRPJuhxuc2Hqn0Rjb39sDX2hssHvr9Qx6EFhEin0NyjM_sY4ii0UMkbHHA-C3zMsAuLZuvzH8Wj-UKTLMoS1lxJvMQD_ijiSnmgsdkGiyVkBaVOw1KCDvaBfKbj0mefuu7ShQnWyDiBbdeLWtvTGdWUB9N4ZjiuuyYDIST3clffAIckcJmPngcKResMiILqUutwpzDs7WjPQn9EfpI_stiD8MnI5x2T7Si6fKOkapOXp_WwOJ8_nCaZd_st3ghJCtQ3hDGdUaCVlOLGgkOGXbXZfbpd7pVTW6aiCBw8obHnwe-VXSxM4kh7_j8ZAc__PknmI6RYLIWWAFtGh-F5_jZHaThN8dY6BWe1962m_v865zg_pCQkcllLiJBuJSmYeBuICm-YqjbMLahs3HJgzo1M5cqNXALFvQgl0WL4RvucqEtrtYX5SyHgWi9mj9GY",
    "expiresIn": "1d",
    "user": {
        "id": "6085aab3253d62474bc59a01",
        "name": "awais",
        "username": "awais",
        "email": "email@gmail.com",
        "balance": 0,
        "img": ""
    }
}
```
 
Errors

```json
{
    "message": "Incorrect username or password! Please try again."
}
```

***
### All Friends
**/auth/all-friends/**
***

Description 

This starts and handles a user login session.
Creates a token for the active user and the token remains active for 1 day(s). 

URL Structure

```
https://spotme.com/auth/login
```
> Handled from the SpotMe.com URL directly

Method

```
POST
```
Example

```
 https://spotme.com/auth/login?email=<email>&password=<password>
```

Returns
```json
{
    "message": "Successfully logged in the user!",
    "token": "Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiI2MDg1YWFiMzI1M2Q2MjQ3NGJjNTlhMDEiLCJpYXQiOjE2MTkzNzI4OTM5NTIsImV4cCI6MTYxOTM3Mjk4MDM1Mn0.rHyQyn4FbvwA3bHlWx5jjV0Ew1zzEoc39uDbcju0vqIsInmXLuZOTwtJ6tVJjk0AUBQNbk4wpr7NqLGsdbBAKCYkMpBTyvPdmFm2fXF2mOj-50PxT0HITE4T8VeJMMwwrWM2zl7Ll8NMXtTMwBcKndr4A88tkOE0GyQOxxA0iZ4G2hAZ6UNTl_XiyHt6bMMkLgFVV1Wq9NzvdFMoZd60UFoGzGb8btIjr-bL1LwCr6xGuRPJuhxuc2Hqn0Rjb39sDX2hssHvr9Qx6EFhEin0NyjM_sY4ii0UMkbHHA-C3zMsAuLZuvzH8Wj-UKTLMoS1lxJvMQD_ijiSnmgsdkGiyVkBaVOw1KCDvaBfKbj0mefuu7ShQnWyDiBbdeLWtvTGdWUB9N4ZjiuuyYDIST3clffAIckcJmPngcKResMiILqUutwpzDs7WjPQn9EfpI_stiD8MnI5x2T7Si6fKOkapOXp_WwOJ8_nCaZd_st3ghJCtQ3hDGdUaCVlOLGgkOGXbXZfbpd7pVTW6aiCBw8obHnwe-VXSxM4kh7_j8ZAc__PknmI6RYLIWWAFtGh-F5_jZHaThN8dY6BWe1962m_v865zg_pCQkcllLiJBuJSmYeBuICm-YqjbMLahs3HJgzo1M5cqNXALFvQgl0WL4RvucqEtrtYX5SyHgWi9mj9GY",
    "expiresIn": "1d",
    "user": {
        "id": "6085aab3253d62474bc59a01",
        "name": "awais",
        "username": "awais",
        "email": "email@gmail.com",
        "balance": 0,
        "img": ""
    }
}
```
 
Errors

```json
{
    "message": "Incorrect username or password! Please try again."
}
```

***
### Add Friend
**/auth/add-friend/**
***

Description 

This starts and handles a user login session.
Creates a token for the active user and the token remains active for 1 day(s). 

URL Structure

```
https://spotme.com/auth/login
```
> Handled from the SpotMe.com URL directly

Method

```
POST
```
Example

```
 https://spotme.com/auth/login?email=<email>&password=<password>
```

Returns
```json
{
    "message": "Successfully logged in the user!",
    "token": "Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiI2MDg1YWFiMzI1M2Q2MjQ3NGJjNTlhMDEiLCJpYXQiOjE2MTkzNzI4OTM5NTIsImV4cCI6MTYxOTM3Mjk4MDM1Mn0.rHyQyn4FbvwA3bHlWx5jjV0Ew1zzEoc39uDbcju0vqIsInmXLuZOTwtJ6tVJjk0AUBQNbk4wpr7NqLGsdbBAKCYkMpBTyvPdmFm2fXF2mOj-50PxT0HITE4T8VeJMMwwrWM2zl7Ll8NMXtTMwBcKndr4A88tkOE0GyQOxxA0iZ4G2hAZ6UNTl_XiyHt6bMMkLgFVV1Wq9NzvdFMoZd60UFoGzGb8btIjr-bL1LwCr6xGuRPJuhxuc2Hqn0Rjb39sDX2hssHvr9Qx6EFhEin0NyjM_sY4ii0UMkbHHA-C3zMsAuLZuvzH8Wj-UKTLMoS1lxJvMQD_ijiSnmgsdkGiyVkBaVOw1KCDvaBfKbj0mefuu7ShQnWyDiBbdeLWtvTGdWUB9N4ZjiuuyYDIST3clffAIckcJmPngcKResMiILqUutwpzDs7WjPQn9EfpI_stiD8MnI5x2T7Si6fKOkapOXp_WwOJ8_nCaZd_st3ghJCtQ3hDGdUaCVlOLGgkOGXbXZfbpd7pVTW6aiCBw8obHnwe-VXSxM4kh7_j8ZAc__PknmI6RYLIWWAFtGh-F5_jZHaThN8dY6BWe1962m_v865zg_pCQkcllLiJBuJSmYeBuICm-YqjbMLahs3HJgzo1M5cqNXALFvQgl0WL4RvucqEtrtYX5SyHgWi9mj9GY",
    "expiresIn": "1d",
    "user": {
        "id": "6085aab3253d62474bc59a01",
        "name": "awais",
        "username": "awais",
        "email": "email@gmail.com",
        "balance": 0,
        "img": ""
    }
}
```
 
Errors

```json
{
    "message": "Incorrect username or password! Please try again."
}
```
***

### Handle Friend Request
**/auth/handle-friend-request/**
***

Description 

This starts and handles a user login session.
Creates a token for the active user and the token remains active for 1 day(s). 

URL Structure

```
https://spotme.com/auth/login
```
> Handled from the SpotMe.com URL directly

Method

```
POST
```
Example

```
 https://spotme.com/auth/login?email=<email>&password=<password>
```

Returns
```json
{
    "message": "Successfully logged in the user!",
    "token": "Bearer eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCJ9.eyJzdWIiOiI2MDg1YWFiMzI1M2Q2MjQ3NGJjNTlhMDEiLCJpYXQiOjE2MTkzNzI4OTM5NTIsImV4cCI6MTYxOTM3Mjk4MDM1Mn0.rHyQyn4FbvwA3bHlWx5jjV0Ew1zzEoc39uDbcju0vqIsInmXLuZOTwtJ6tVJjk0AUBQNbk4wpr7NqLGsdbBAKCYkMpBTyvPdmFm2fXF2mOj-50PxT0HITE4T8VeJMMwwrWM2zl7Ll8NMXtTMwBcKndr4A88tkOE0GyQOxxA0iZ4G2hAZ6UNTl_XiyHt6bMMkLgFVV1Wq9NzvdFMoZd60UFoGzGb8btIjr-bL1LwCr6xGuRPJuhxuc2Hqn0Rjb39sDX2hssHvr9Qx6EFhEin0NyjM_sY4ii0UMkbHHA-C3zMsAuLZuvzH8Wj-UKTLMoS1lxJvMQD_ijiSnmgsdkGiyVkBaVOw1KCDvaBfKbj0mefuu7ShQnWyDiBbdeLWtvTGdWUB9N4ZjiuuyYDIST3clffAIckcJmPngcKResMiILqUutwpzDs7WjPQn9EfpI_stiD8MnI5x2T7Si6fKOkapOXp_WwOJ8_nCaZd_st3ghJCtQ3hDGdUaCVlOLGgkOGXbXZfbpd7pVTW6aiCBw8obHnwe-VXSxM4kh7_j8ZAc__PknmI6RYLIWWAFtGh-F5_jZHaThN8dY6BWe1962m_v865zg_pCQkcllLiJBuJSmYeBuICm-YqjbMLahs3HJgzo1M5cqNXALFvQgl0WL4RvucqEtrtYX5SyHgWi9mj9GY",
    "expiresIn": "1d",
    "user": {
        "id": "6085aab3253d62474bc59a01",
        "name": "awais",
        "username": "awais",
        "email": "email@gmail.com",
        "balance": 0,
        "img": ""
    }
}
```
 
Errors

```json
{
    "message": "Incorrect username or password! Please try again."
}
```
***

