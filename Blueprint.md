# Goal

Protect the Keystone API from excessive usage.

# Scope

This rate limiter is purely a software based solution. The change requires the addition of contrib code as well as paste configuration changes.

# Proposed Solution

To insure that requests are processed quickly the rate limiter will be implemented as middleware. This minimizes resource consumption. Since the filter is implemented in middleware all valid requests pass through the new code; hence the code must run as fast as possible. To guarantee speed the code should be able to determine whether to allow a token request with local resources, where local means available on the host. The proposed solution has a memory profile of O(n) (where n is the number of keys--users or IP addresses) and a time profile of O(1).
