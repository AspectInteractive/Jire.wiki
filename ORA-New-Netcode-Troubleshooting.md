An issue was identified with the [new netcode](https://github.com/OpenRA/OpenRA/pull/19588) for ORA, which attempts to add dynamic latency to ORA. It was found that [50 ms of lag](https://github.com/OpenRA/OpenRA/pull/19588#issuecomment-899032305) is being introduced as a result of net code changes, when compared to setting netTickScale to 1 in the current net code. The below HTML file contains the steps for removing this lag, which reveals which parts are introducing it:

### Light background version
https://www.dropbox.com/s/9iaebla4ia1d717/new_netcode_latency_removal.html?dl=0

### Dark background version
https://www.dropbox.com/s/fcs9d4o8uj3pcsw/new_netcode_latency_removal_dark.html?dl=0