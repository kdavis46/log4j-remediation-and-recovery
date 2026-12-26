# What would let the owner close the finding?

These prompts extend the training case. The [sample tracker](remediation-tracker.csv) uses fictional services to show the decisions and does not represent an actual incident.

## Walkthrough

**Customer portal** — The inventory mentions a Java application, but gives no component version. Assign the application owner to obtain the deployed dependency inventory. Keep the exposure assessment open.

**Reporting service** — In this example the owner confirms the component falls within the advisory scope. Capture the change reference, affected deployments, owner and planned update. A planned change leaves the finding open.

**Batch processor** — The owner reports an update. Request the deployed component version from each instance, the timestamp of the check and a successful business transaction test. If any instance lacks evidence, return it for follow-up.

## Separate recovery exercise

Record the archive source, recovery attempt outcome and any available baseline for an integrity comparison. Keep restored content isolated pending review. Record who verified the contents and who can approve returning a service to use. The archive exercise alone cannot establish system health.
