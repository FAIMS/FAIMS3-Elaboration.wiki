# Technical design questions

## Who reviews/approves PRs (and who does not count as a reviewer/approver)?

BBS: @stevecassidy has ultimate authority, but I see no reason why you folks can't PR each others' code. I will defer to his opinion (and time) here.

## What browsers are we targeting (and what minimum versions)?


Summary: Modern devices purchased in 2020 by academics should work with FAIMS 3. Anything earlier than that should be by luck. Modern browsers that are actively patched should work. 

**Browsers**

Chrome-latest
Firefox-latest
Safari-latest
Edge-latest (which is effectively chromium)

**Android API**
We need to be confident to be able to upload to Google Play: https://developer.android.com/distribute/best-practices/develop/target-sdk

Thus, we're targeting API 30 with a plan to upgrade API versions as soon as proper stable hardware-based testing of the next API is available. We will want to have our production version be on the latest API in 2022. 

**iOS Version**

Let's start by targeting iOS 14. We'll be 2-3 years behind the curve when we release, so we'll want to make sure incrementing versions is painless as possible.


## What are the minimum device specs (e.g. minimum android/iOS version, hardware)?

Summary: ChromeOS devices purchased the year of release, phones purchased the year of release, and laptops purchased in 2020 are our targets. We will pin to latest android API and latest iOS version to avoid being locked out of the respective app stores even though this will cause us to not be compatible with other devices. 

Pragmatically speaking, I would expect it to work on phones that have all the latest updates applied and have not hit end-of-life support-wise. Win10 with latest patches. macOS 10.15 and 11 for now. I have a new Pixel 4 and I would expect to be able to perform the UAT on it, but not any of my older phones. (There doesn't seem to be a huge performance difference between Pixels 4 and 5). 

Intel, Apple's M1 and low-power ARM processors should be supported. (ARM support only on 20.04 LTS with a planned jump to 22.04 when it releases). Anticipate that the production UAT will be on a solar/battery powered server or some other situation equivalent to a week in the bush with only solar power and airplane rated batteries to provide connectivity. However, whatever that system is running will be the latest OS possible, and we can specify ram and disk up to the available power budget.

Otherwise, see above.

## What versions of software are we using/what's our upgrade policy (e.g. minimum versions)?

Our goal is that nothing that we are using should have an announced end of life within 2-3 years of project end. We should be targeting only the latest android API (due to Google Play store acceptance issues) and we should never leave the super-majority iOS/iPadOS bars of https://developer.apple.com/support/app-store/

Latest versions of the OSes only, and we start testing upgrades when the developer releases are published. 

## When the CI breaks, who is in change of fixing it?

* When the CI system itself breaks on a previously working build, @denubis is responsible for fixing the infrastructure. 
* If a build breaks unit tests, the build should be fixed or a new patch submitted for the unit tests. (Let's avoid commenting out testing.)
* If a build breaks integration/e2e tests, start a conversation with @riniangreani to identify the cause of the problem.

* Are we forking the central repository, or pushing to branches on it? (edited) 

BBS: I believe we are using the Git Flow methodology (https://nvie.com/posts/a-successful-git-branching-model/, https://datasift.github.io/gitflow/IntroducingGitFlow.html) We will have main branch on FAIMS3 and will have functional branches inside FAIMS3. 

James: "I've also been using https://bors.tech/, which can be used to prevent the CI from breaking as frequently. " 

BBS: I am happy to apply whatever methodology you folks decide.

## Also, how much are we using "GitHub affiliated" services (e.g. codecov/coveralls for coverage, there's other GitHub apps which may be useful)?

As much as needed, keeping in mind that they should be expected to last till 2027. 