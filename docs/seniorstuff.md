# what is p99 
it determines how much transactions in our app are fast and reliable for 99 percentage of req.
an average latency (p50) percentile can hide slow request but p99 tells us more precise how slow is the app for that 1 percentage users
for example P99 latency is 800ms. means 1 percent is more than 800ms.

# What is SLO (service Level objective)
it is a target that we set for defining how much fast and reliable our app should be. for example we set SLO to 99.9%. means this much of reqs must be successfull and if the 0.1% missed, its acceptable.
with this setting we can manage our error budget. if the errors accrued more that 0.1% we should decide what to do.
error budget helps team to make a balance between feature development adn maintaining the app:
- Budget available: Continue releasing features.
- Budget exhausted: Prioritize bug fixes, performance and stability improvements.
- Error budget = How much failure can we tolerate.

# Cache Hit ratio
it tells us how much reqs will be responded from cache service and how much not. higher ratio means lower response latency, lower server and db workload and better performance 

# Idempotency 
means a specific action if retries multiple times must result to same outcome.
retrying a checkout which decrease the user balance must not decrease it multiple times. 
we handle this case with generating Idempotency key in frontend and send it to backend.