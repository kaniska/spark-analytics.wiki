### Basic Concepts

RDDs are immutable collections of objects distributed all across the cluster.

Transformations like map, filter , group by , join  are completely lazy and parallelized.

Actions (count, collect) actually execute transformations and persists into a storage.

Caching offers reusability.

Run pyspark

pyspark shell creates the Spark Context

Ref : http://spark.apache.org/docs/latest/api/python/pyspark.html
      http://spark.apache.org/docs/latest/programming-guide.html
      http://people.csail.mit.edu/matei/papers/2012/nsdi_spark.pdf
pip install numpy
pip install scipy
pip install scikit-learn
