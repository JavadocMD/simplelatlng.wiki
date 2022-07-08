_This write-up concerns all SimpleLatLng versions 1.4.x and earlier._

## Intro

While working on optimizing the Geohasher class, I began to suspect SimpleLatLng's geohash decoding wasn't quite correct. After some investigation I must conclude that SimpleLatLng does incorrectly decode geohashes for some values.

The magnitude of the potential error is small: plus-or-minus one-millionth of a degree, our designed precision. Effected values also exhibit hashing instability; that is, a LatLng hashed, decoded, and hashed again may produce a different result. Only you can determine if this impacts your use-case.

Details follow, but in short I believe there is no minor-version-appropriate fix for this issue. Geohash is (very slightly) incompatible with our fixed-precision representation of latitude and longitude. I am considering a SimpleLatLng major-version rewrite that discards fixed precision (among other improvements) and would resolve this issue, but I have no timeline for that as of yet.

## The problem

[The geohash spec](https://en.wikipedia.org/wiki/Geohash#Technical_description) provides an algorithm for decoding hashes. Each bit in the encoding increases the precision of the result, progressively narrowing the minimum and maximum bounds (a bounding box) around the "true" answer. The single number taken as a result is merely the mean value of the bounds. Any decoded geohash is thus an estimate of a coordinate, and it's up to us to select a level of precision that befits our use-case by adding more characters to the hash when it's created. Critically, the spec states a decoded number should never be rounded such that the result would land outside the range of the final step's "minimum" and "maximum" bounds.

Following the algorithm for the article's example, decoding latitude bits `101111001001`, we wind up with the following numbers in our final step:

```
final min  = 42.5830078125
final mean = 42.60498046875
final max  = 42.626953125
```

So we could round to 42.61 or 42.6 if we wished, but not 43 because this would be greater than the max. Makes sense! If we were to round to something outside of those bounds, the resulting coordinate re-hashes into a _different_ bounding box and so a _different_ hash value. This would make our hash unstable.

From a certain perspective, geohash, designed to support adjustable precision, is an unnatural fit for a library designed for fixed precision. When I first wrote SimpleLatLng, I believed this would not cause significant problems as long as I used the nearest matching precision standard between the two. (This is why we create 12-character geohashes. That's 30 bits each to encode latitude and longitude, and yields approximately 1.9 cm and 3.7 cm resolution respectively.) However I've found my original belief to be ill-founded.

SimpleLatLng by design must round to six decimal places when creating a LatLng. When decoding geohashes the implementation attempts to obey the min/max rule, but it will ultimately return a value that falls outside of the min/max rather than, say, throw an exception.

Let's consider an example where SimpleLatLng goes off-spec. For the longitude bit sequence `100000000000000101010000111010` our final numbers are:

```
final min  = 0.007229223...
final mean = 0.007229391...
final max  = 0.007229559...
```

Neither truncating to 0.007229 nor rounding up to 0.007230 are valid. Both are outside the min/max range. Only increasing precision to a seventh digit would suffice: 0.0072294 is valid (rounding half-up with a scale of 7). The issue arises, essentially, because at 30 bits the error bounds in the final step are ±1.6E-7. This means the acceptable bounds can fall entirely "between the cracks" of our precision (1E-6) and invalidate every less-precise number.

The same example also demonstrates hash instability. Take the longitude bits above and combine them with the latitude bits for 0 and you get the geohash `s00000j202n8`.

```java
String a = "s00000j202n8";
LatLng x = Geohasher.decode(a); // x = LatLng(0.000000,0.007229)
String b = Geohasher.hash(x); // b = "s00000j202n2"
// s00000j202n8 is not equal to s00000j202n2
```

How common is this numerical happenstance? I wrote a script to decode every possible 30-bit value and keep track of whether they could be decoded to-spec using one of three [rounding strategies (half-up, up, or down)](https://docs.oracle.com/javase/8/docs/api/java/math/RoundingMode.html) or if no valid 6-digit round exists. For longitude values, only 33.5% can be expressed with 6-digit precision while the other 66.5% cannot. For latitude values the situation is even worse because the error bounds are narrower by a factor of two.

```
Valid 6-digit rounding for all possible 30-bit longitudes:

	total: 1073741823
half-up:  360000511 (33.5%)
     up:          0
   down:          0
   none:  713741312 (66.5%)

Valid 6-digit rounding for all possible 30-bit latitudes:

	total: 1073741823
half-up:  180000255 (16.8%)
     up:          0
   down:          0
   none:  893741568 (83.2%)
```

So this is not a rare issue.

## Solutions?

How about using a different number of characters when geohashing?

Using more characters (more bits per value) does not improve our situation -- that only further narrows the final bounds which are already too narrow.

Less characters? Using 11 character hashes does indeed solve our rounding problem but introduces a new one -- our geohash resolution would be closer to 15 cm (for latitude and longitude) which is insufficient to match LatLng. Not only would we lose precision in the hashing, but the hashes would be unstable yet again.

I believe the best solution, ultimately, is to abandon fixed-precision representation of latitude and longitude. To give the user more tools to control precision how they see fit for their use-case. Ideally with some sensible defaults and basic guidance. But this would be a major-version, backwards-incompatible rewrite.

For the v1 line and for the sake of not disrupting existing functionality, I believe the only available choice is to understand this issue as an unfortunate truth. If this is problematic for your use-case, at this time I can only encourage you to use another geohashing library and to offer my apologies that this was not more clearly understood until now. My goal for this library was and still is to provide safe bounds in which to utilize coordinate data without having to be a GIS expert. I will continue working towards that goal.