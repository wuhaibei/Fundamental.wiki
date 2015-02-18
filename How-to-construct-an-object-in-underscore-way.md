**Underscore is a powerful javascript library which makes javascript more functional.**

Here, I would like to use "reduce" function to initialize a new object which keeps count for each bucket group. 

The object will like this:

    var obj = {
        "bucket0": 0,
        "bucket1": 0,
        "bucket2": 0,
        ...
    }

Assume the number of buckets are 8

    var numOfBuckets = 8

How to build this object in the underscore way
     
     // create a buckets array
     var bucketsAry = _(numOfBuckets).times(function(index){
        return 'bucket' + index;
     });

     var obj = {};
     // generate a new obj
     _.reduce(bucketsAry, function(memoObj, bucket){
        memoObj[bucket] = 0;
        return memoObj;
     }, obj);

Are codes readable for you? If not, you might need to look at this http://underscorejs.org/
    