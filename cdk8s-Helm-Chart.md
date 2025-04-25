Bundles a cdk8s chart as a Helm chart and deploys the cdk8s resources as a Helm chart.

It does this by rendering all chart resources into a single values item.

Is used in the same way as the `aws-cdk.aws_eks.HelmChart` resource, but instead of passing in a `chart` or `chart_asset`, pass an instance of `cdk8s.Chart` to the `cdk8s_chart` parameter.

> [!IMPORTANT]
> The cdk8s chart passed to the construct MUST have a namespace specified in the chart properties. This can be done by passing a string to the `namespace` argument in the `super().__init__()` call for the chart (see [here](https://cdk8s.io/docs/latest/reference/cdk8s/python/#chart))

## Example Usage

```python
# Import the class
from ca_cdk8s_constructs.cdk8s_helm_chart import Cdk8sHelmChart

# Define your custom cdk8s chart
cdk8s_chart = MyApplicationChart(cdk8s_app, "example-chart")

# Deploy cdk8s chart as a Helm chart to the specified cluster
helm_chart = Cdk8sHelmChart(
    self,                          # Reference to the CDK stack/construct
    "chart-deployment",            # A generic name for the resource within the CDK app
    name="example-application",    # The name of the Helm release
    app_version=image_tag,         # Can be anything, but an image tag or has is a good example
    cdk8s_chart=cdk8s_chart        # The cdk8s chart you want to deploy
    cluster=cluster,               # The cluster you want to deploy to as a CDK iCluster object
)
```


