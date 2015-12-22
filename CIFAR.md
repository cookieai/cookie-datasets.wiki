> [Wiki](Home) ▸ **Formats** ▸ **CIFAR**

## Using the Data Reader

### Package
The CIFAR reader is defined in the `ai.cookie.spark.sql.sources.cifar` package.

### Parameters
| Parameter | Description                                                                        |
| --------- | ---------------------------------------------------------------------------------- |
| path      | An absolute (or relative) URI to a MNIST data file (in binary format).             |
| format    | A enum value of 'CIFAR-10' or 'CIFAR-100', indicating the format of the data file. |

### Columns
_Note: the coarseLabel column is only available with the CIFAR-100 variant._

| Column      | Description                                                   |
| ----------- | ------------------------------------------------------------- |
| label       | A nominal label indicating the fine-grained image category.   |
| coarseLabel | A nominal label indicating the coarse-grained image category. |
| features    | A vector containing the raw image data.                       |

### Feature Data
The feature data is encoded in a one-dimensional [Vector](http://spark.apache.org/docs/latest/api/scala/index.html#org.apache.spark.mllib.linalg.Vector) for interoperability with Spark ML.   The underlying image data is 3-dimensional: 3 channels X 32 pixels (height) X 32 pixels (width).   The data is encoded as a raveled, row-major vector.
 
### Metadata
The `coarseLabel`, `label` and `features` columns contain relevant metadata, based on the CIFAR dataset definition.  See the walkthrough for details.

## Walkthrough
Here's a quick walkthrough based on [examples/cifar.script.scala](../blob/master/examples/cifar.script.scala).

_Note: the example script is compatible with Mac OS X and Linux only, due to the use of the `tar` command._

### Running the Example
The example script is intended to be used with `spark-shell`.   For help with installing Spark, see the [Installation](Installation#appendix-installing-apache-spark) page.  This section also assumes you've checked out the **cookie-datasets** project to a working directory.

From the working directory, launch the example script with `spark-shell`.   The script will download the CIFAR dataset to a temporary directory, then load and manipulate a few DataFrames based on it.

```
$ spark-shell --packages "ai.cookie:cookie-datasets_2.10:0.1.0" -i examples/cifar.script.scala
```
When the script completes, the shell stays running.   Press CTRL-D to quit.

### Loading a DataFrame

#### Scala
For Scala code, a convenient `read` method is provided:
```
import ai.cookie.spark.sql.sources.cifar._
val df1 = sqlContext.read.cifar("cifar-100-binary/train.bin", format = "CIFAR-100")
df1.sample(false, 0.1).show()
```

Which outputs:
```
df1: org.apache.spark.sql.DataFrame = [coarseLabel: double, label: double, features: vector]
+-----------+-----+--------------------+
|coarseLabel|label|            features|
+-----------+-----+--------------------+
|        2.0| 70.0|[-108.0,-106.0,-1...|
|        4.0| 51.0|[44.0,43.0,42.0,3...|
|        4.0| 53.0|[122.0,-125.0,-10...|
|       14.0| 35.0|[61.0,61.0,62.0,6...|
|        0.0|  4.0|[71.0,77.0,83.0,8...|
|       15.0| 29.0|[73.0,66.0,71.0,7...|
|        3.0| 28.0|[-74.0,-70.0,-67....|
|       16.0| 65.0|[46.0,49.0,51.0,8...|
|       11.0| 31.0|[-66.0,-67.0,-65....|
|       13.0| 79.0|[-124.0,127.0,125...|
|       19.0| 81.0|[45.0,49.0,48.0,5...|
|        8.0| 43.0|[95.0,101.0,111.0...|
|       14.0| 46.0|[-1.0,-24.0,-53.0...|
|       16.0| 80.0|[-47.0,-54.0,-52....|
|       10.0| 49.0|[109.0,109.0,109....|
|       13.0| 45.0|[-15.0,-18.0,-16....|
|        2.0| 62.0|[114.0,113.0,115....|
|        5.0| 86.0|[55.0,54.0,55.0,5...|
|       19.0| 81.0|[-75.0,-100.0,-11...|
|        5.0| 40.0|[-1.0,-5.0,-4.0,-...|
+-----------+-----+--------------------+
```

#### SQL
For Spark SQL, a default datasource is provided, with which to register a temporary table:
```
CREATE TEMPORARY TABLE cifar100
USING ai.cookie.spark.sql.sources.cifar
OPTIONS (path "cifar-100-binary/train.bin", format "CIFAR-100")
```

### Leveraging Metadata
The loaded DataFrame contains useful metadata for interoperability with Spark ML.

#### Labels
The CIFAR dataset labels each example with a category such as airplane or automobile.   The labels are encoded as _nominal values_, meaning indices that refer to a lookup table.   Spark ML provides support for storing the lookup table as schema metadata.

Given a CIFAR dataset (loaded as `df1` here), the lookup table may be obtained as follows:
```
scala> val labelAttrs = Attribute.fromStructField(df1.schema("label"))
labelAttrs: org.apache.spark.ml.attribute.Attribute = {"vals":["apple","aquarium_fish","baby","bear","beaver","bed","bee","beetle","bicycle","bottle","bowl","boy","bridge","bus","butterfly","camel","can","castle","caterpillar","cattle","chair","chimpanzee","clock","cloud","cockroach","couch","crab","crocodile","cup","dinosaur","dolphin","elephant","flatfish","forest","fox","girl","hamster","house","kangaroo","keyboard","lamp","lawn_mower","leopard","lion","lizard","lobster","man","maple_tree","motorcycle","mountain","mouse","mushroom","oak_tree","orange","orchid","otter","palm_tree","pear","pickup_truck","pine_tree","plain","plate","poppy","porcupine","possum","rabbit","raccoon","ray","road","rocket","rose","sea","seal","shark","shrew","skunk","skyscraper","snail","snake","spider","squirrel"...
```

The metadata may be used to render a more readable view of the data: 

```
import org.apache.spark.ml.Pipeline
import org.apache.spark.ml.feature.IndexToString
val pipe = new Pipeline().setStages(Array(
    new IndexToString().setInputCol("coarseLabel").setOutputCol("coarse"),
    new IndexToString().setInputCol("label").setOutputCol("fine")
  ))
pipe.fit(df1).transform(df1).select("coarse", "fine", "features").sample(false, 0.1).show

```
Which outputs:
```
pipe: org.apache.spark.ml.Pipeline = pipeline_a0dcb44439d9
+--------------------+----------+--------------------+
|              coarse|      fine|            features|
+--------------------+----------+--------------------+
|          vehicles_1|   bicycle|[88.0,104.0,112.0...|
|              people|       boy|[-72.0,-66.0,-65....|
|               trees|maple_tree|[54.0,61.0,58.0,6...|
|       small_mammals|   hamster|[60.0,60.0,95.0,1...|
|     aquatic_mammals|      seal|[72.0,71.0,70.0,7...|
|          vehicles_2|   tractor|[42.0,38.0,43.0,4...|
|large_natural_out...|     cloud|[61.0,62.0,61.0,6...|
|large_man-made_ou...|      road|[117.0,119.0,118....|
|               trees|  oak_tree|[65.0,89.0,104.0,...|
|             flowers|     poppy|[-71.0,-87.0,-74....|
|household_electri...|      lamp|[-1.0,-1.0,-1.0,-...|
|      medium_mammals| porcupine|[97.0,103.0,109.0...|
|          vehicles_1|motorcycle|[-98.0,-96.0,-93....|
|non-insect_invert...|    spider|[-100.0,-89.0,-94...|
|large_omnivores_a...|chimpanzee|[-72.0,-88.0,-84....|
|     aquatic_mammals|      seal|[95.0,104.0,117.0...|
|          vehicles_2|lawn_mower|[96.0,75.0,56.0,6...|
|     food_containers|    bottle|[-96.0,-94.0,-89....|
| household_furniture|     couch|[-1.0,-4.0,-4.0,-...|
|              people|       man|[-1.0,-1.0,-1.0,-...|
+--------------------+----------+--------------------+
```

#### Features
The features column has useful metadata too, conveying the number of dimensions to expect in the feature vectors:
```
scala> val numDimensions = AttributeGroup.fromStructField(dfM.schema("features")).size
numDimensions: Int = 3072
```

(Experimental) The features metadata also conveys details about the image shape (in row-major notation):
```
scala> val imageShape = dfM.schema("features").metadata.getLongArray("shape")
imageShape: Array[Long] = Array(3, 32, 32)
```
The above indicates that the shape is 3 channels X 32 height X 32 width.
