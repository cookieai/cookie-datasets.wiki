> [Wiki](Home) ▸ **Formats** ▸ **MNIST**

## Using the Data Reader

### Package
The MNIST reader is defined in the `ai.cookie.spark.sql.sources.mnist` package.

### Parameters
| Parameter | Description                                                                            |
| --------- | -------------------------------------------------------------------------------------- |
| labelsPath      | An absolute (or relative) URI to an MNIST labels data file (**binary** variant, e.g. t10k-labels-idx1-ubyte). |
| imagesPath      | An absolute (or relative) URI to an MNIST images data file (**binary** variant, e.g. t10k-images-idx3-ubyte). |
| maxSplitSize    | An integer value constraining the maximum size (in bytes) of a DataFrame partition (default 10MB).|
| maxRecords      | An integer value limiting the total number of records to produce.                |

### Schema

| Column      | Description                                                                             |
| ----------- | --------------------------------------------------------------------------------------- |
| label       | The digit represented by the image.                                                     |
| features    | A raw image of a digit.                                                                 |

#### Feature Data
The feature data is encoded in a [Vector](http://spark.apache.org/docs/latest/api/scala/index.html#org.apache.spark.mllib.linalg.Vector) for interoperability with Spark ML.   
 
#### Metadata
The `label` and `features` columns contain relevant metadata, based on the MNIST dataset definition.  

| Column      | Description                                                                             |
| ----------- | --------------------------------------------------------------------------------------- |
| label       | None                                                                                    |
| features    | (experimental) A metadata value named 'shape' (as Array[Long]) indicating the height x width of each image. |                                                             

## Walkthrough
_Coming soon_

```
import ai.cookie.spark.sql.sources.mnist._
val df = sqlContext.read.mnist("t10k-images-idx3-ubyte", "t10k-labels-idx1-ubyte")
```