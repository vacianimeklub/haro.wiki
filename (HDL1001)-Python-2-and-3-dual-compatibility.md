- Draft started: 2019-06-05
- Status: active

## Decision and reasoning

Haro should be able to run both on the latest Python 2.7 and 3.7 branch (defaulting to 3.7), adding support for the more recent Python versions as they come out, supporting the last two 3.x release. All automated testing should be able to run using any of those Python versions.

While Haro runs on a 3.7 environment right now, I would like to use this project as an opportunity to learn about writing code which is compatible with 2.x + 3.x.

## Implementation notes

For handling multiple Python versions, tox was introduced and all the helper scripts were modified to use tox and the virtualenv it creates: https://github.com/vacianimeklub/haro/pull/1.