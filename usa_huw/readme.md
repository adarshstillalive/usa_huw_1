Repository Init Content
=======================

Your project description here.

this is the bpm flow for USA HUW.

Cloned from HUW_Health_NON_STP. Deployment identity is `com.huw:usa_huw:1.0.0-SNAPSHOT`
and every process ID is prefixed `usa_huw.`, so this deploys as its own KIE container.

NOTE: backend service URLs still resolve via the `IN_BASE_HEALTH_URL` environment
variable and fall back to the Health cluster hostnames. Repoint these before this
project runs anywhere it must not share Health's backend.
