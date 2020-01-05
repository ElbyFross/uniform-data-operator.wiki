# Remarks
An API that implements the [Boyer-Moore](https://en.wikipedia.org/wiki/Boyer%E2%80%93Moore_string-search_algorithm) algorithm adapted for binary data. That suitable if you should to find exact fragment into the binary array.

* The API located into the `UniformDataOperator.Binary.BoyerMoore` static class.
* Handles converting string to the binary data.

# Example
## Substring search
The following example searching for a start index of a subscrting into a string.

#### C#
```
string input = "That the string for scan that would be converted to binary format.";
string fragment = "the string for scan";

int index = BoyerMoore.IndexOf(input, fragment);
```
The `index` will equal to 5.

## Binary search
The following example searching for bytes subsequence into an bytes array.
#### C# 
```
byte[] i = new byte[] { 0x00, 0x01, 0x02, 0x03, 0x04, 0x05 };
byte[] f = new byte[] { 0x02, 0x03};

int idx2 = BoyerMoore.IndexOf(i, f);
```
The `idx2` will equal to 2.