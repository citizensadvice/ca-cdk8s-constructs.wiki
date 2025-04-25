# cdk8s Helm Chart

Bundles a cdk8s chart as a Helm chart and deploys the cdk8s resources as a Helm chart.

It does this by rendering all chart resources into a single values item.

Is used in the same way as the `aws-cdk.aws_eks.HelmChart` resource, but instead of passing in a `chart` or `chart_asset`, pass an instance of `cdk8s.Chart` to the `cdk8s_chart` parameter.

## Examples

```python
# Define your cdk8s app
cdk8s_app = cdk8s.App()

# Add your custom chart to the cdk8s app
cdk8s_chart = ApplicationChart(cdk8s_app, "example-chart")

# Deploy cdk8s chart as a Helm chart to the specified cluster
helm_chart = Cdk8sHelmChart(
    self,
    "example-helm-chart",
    name="example-application",
    app_version=image_tag,
    cdk8s_chart=cdk8s_chart
    cluster=cluster,
)
