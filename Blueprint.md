# Goal

Protect the Keystone API from excessive usage.

# Scope

This rate limiter is purely a software based solution. The change requires the addition of contrib code as well as paste configuration changes.

# Proposed Solution

To insure that requests are processed quickly the rate limiter will be implemented as middleware. This minimizes resource consumption. Since the filter is implemented in middleware all valid requests pass through the new code; hence the code must run as fast as possible. To guarantee speed the code should be able to determine whether to allow a token request with local resources, where local means available on the host. The proposed solution has a memory profile of O(n) (where n is the number of keys--users, IP addresses. etc.) and a time profile of O(1).

## Rate Limiting Algorithm

The rate limiters are registered into a dictionary mapping method/path to the following:

1. A function that retrieves a key parameter from the request. An example of such a parameter would be the user specified during token creation.
1. A rate limit in requests/second.
1. A dictionary mapping the key to an object containing a circular queue and a time recording the last queue rotation time.

To make this discussion easier to follow, I will simply refer to rate limiting on a per user basis. This key can easily be replaced with IP address or any other parameter that can be gleaned from the request.

To determine whether or not to flag excessive user requests a circular queue containing the number of tokens requested in a finite number of time windows is maintained. The number of requests in each window is weighted with a linearly decaying value (weights are 1, (m-1)/m, ..., 1/m) and combined to get a score. The score is compared against a value determined by the requests/second rate limit and number of worker processes actively serving requests. This method allows for a few requests in a short time span to be allowed, while blocking a sustained "attack."

1. Find the rate limiter based upon the method/path.
1. Find the key using the function that parses the request.
1. Compute the score for the particular user based upon the algorithm describe above.
1. If the score is greater than the test value based upon the number of active workers then return a 429 HTTP code (Too Many Requests).

## Rate Limiting with a Single Process

The key to this algorithm is converting the request frequency and number of active workers to a test value. The formula for request frequency with a single worker process is:

    q = w * f * (1 + (m-1)/m + (m-2)/m + ... + 1/m)

where,

    q is the test value for a single process;
    w is the size of a single time window in the queue in seconds;
    f is the frequency of requests in requests per second; and
    m is the number of windows in the queue.

## Rate Limiting for Multiple Processes

If the work is distributed over n processes, then the test value becomes:

    Q(n) = q / n

Hence, as the number of workers grows, the limit for the weighted score decreases. The key to an algorithm that filters high levels of requests while not raising false positives is a good estimate for n.

## Activity Database

