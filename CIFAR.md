> [Wiki](Home) ▸ **Formats** ▸ **CIFAR**

## Using the Data Reader

## Walkthrough
Here's a quick walkthrough based on [examples/cifar.script.scala](../blob/master/examples/cifar.script.scala).

_Note: the example script is compatible with Mac OS X and Linux only, due to the use of the `tar` command._

### Running the Example
The example script is intended to be used with spark-shell.   For help with installing Spark, see the [Installation](Installation#appendix-installing-apache-spark) page.  This section also assumes you've checked out the **cookie-datasets** project to a working directory.

From the working directory, launch the example script with `spark-shell`.   The script will download the CIFAR dataset to a temporary directory, then load and manipulate a few DataFrames based on it.

```
$ spark-shell --packages "ai.cookie:cookie-datasets_2.10:0.1.0" -i examples/cifar.script.scala
```

