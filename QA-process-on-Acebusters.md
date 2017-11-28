QA process on Acebusters consists from three different steps:

**1. Sandbox testing - story level**

Every developer can request QA support for each story. Requirements for request QA support:
 - story should be testable - all front-end stories could and SHOULD be tested on Sandbox, most of the back-end stories could be tested as well (developer should decide if he needs QA support);
 - story is already deployed to Sandbox environment;

**2. Staging testing - full regression**

Over every new version branch we are executing full regression testing, which consist of following test cases:
- full regression test plan - [https://drive.google.com/open?id=1urd5DyOCunwPzZZTYcGNef0yqw1wt0IeYWmnxYtHWRk](https://drive.google.com/open?id=1urd5DyOCunwPzZZTYcGNef0yqw1wt0IeYWmnxYtHWRk)
- test cases for separate pages:
* Login page test cases - [https://drive.google.com/open?id=1OrgWgVkyr8TBf8UdrPO80e0YV9pQ2uVZqLCmceykXhg](https://drive.google.com/open?id=1OrgWgVkyr8TBf8UdrPO80e0YV9pQ2uVZqLCmceykXhg)
* Register page test cases - [https://drive.google.com/open?id=1PyE9qhU6kVKi1oOhLFLm_XhvB0xCttNGO-RW_NtEHGg](https://drive.google.com/open?id=1PyE9qhU6kVKi1oOhLFLm_XhvB0xCttNGO-RW_NtEHGg)
* Email Confirmation page test cases - [https://drive.google.com/open?id=15fZeaGaje4uYqlgo2IkiELvEkEqKaxDuv7UDVSIH5eA](https://drive.google.com/open?id=15fZeaGaje4uYqlgo2IkiELvEkEqKaxDuv7UDVSIH5eA)
* Generate Secret page test cases - [https://drive.google.com/open?id=1uwE7KPLKDj35JbuNc_dmlS00mg03Q7gJBMPYCzp8aFQ](https://drive.google.com/open?id=1uwE7KPLKDj35JbuNc_dmlS00mg03Q7gJBMPYCzp8aFQ)
* Forgot Password page test cases - [https://drive.google.com/open?id=1rSZjra6mIUMZ8tts8Tq5t2UesGACHhkbS14x69LZozk](https://drive.google.com/open?id=1rSZjra6mIUMZ8tts8Tq5t2UesGACHhkbS14x69LZozk)
* Lobby page test cases - [https://drive.google.com/open?id=1FC8syWM2xT0c27tBDH0lPH4emm0-PvYEjq-2k98gc5g](https://drive.google.com/open?id=1FC8syWM2xT0c27tBDH0lPH4emm0-PvYEjq-2k98gc5g)
* Dashboard page test cases - [https://drive.google.com/open?id=1U85CY6KngThETiPRop1gIyxT0rG2Zcxnty4YenOGgxM](https://drive.google.com/open?id=1U85CY6KngThETiPRop1gIyxT0rG2Zcxnty4YenOGgxM)
* Table page test cases - [https://drive.google.com/open?id=1Tq2esK-0Ut-Qy7hWdudLFdE6rbHWGogG29DdXuiPQTE](https://drive.google.com/open?id=1Tq2esK-0Ut-Qy7hWdudLFdE6rbHWGogG29DdXuiPQTE)

Every failed test case receives a resolution for it's priority. We have 4 levels of severity for issues:
* Critical
* Major
* Minor
* Trivial 

As a result of a full regression testing we are getting combined Release Health Percentage metric which is calculated as a comparison of Passed and Failed test cases.

**3. Production testing - sanity testing**

After fresh version branch is deployed to production environment we are running sanity testing suite which consists of verification of all major functionality. We perform sanity suite instead of regression on production because we want to make quick verification of all major flows.