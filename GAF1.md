# The Graph Alignment Format (GAF)

The master version of this document can be found at <https://github.com/GFA-spec/GFA-spec>.

This document describes **version 1.1** of the Graph Alignment Format (GAF).
It extends the [original GAF format](https://github.com/lh3/gfatools/blob/master/doc/rGFA.md) introduced by minigraph.
The format is a superset of the [PAF format](https://github.com/lh3/miniasm/blob/master/PAF.md).
Sequence names and optional fields follow conventions set in the [SAM format](https://samtools.github.io/hts-specs/SAMv1.pdf).
Difference strings were originally defined in the [minimap2 man page](https://lh3.github.io/minimap2/minimap2.html).
Paths are represented as [GFA](https://gfa-spec.github.io/GFA-spec/GFA1.html) walks or by using [rGFA](https://github.com/lh3/gfatools/blob/master/doc/rGFA.md) stable coordinates.
Reference graphs may have [pggname](https://github.com/jltsiren/pggname) stable names.

## Overview

GAF is a tab-delimited file format for sequence alignments to bidirected sequence graphs.
The file is encoded in UTF-8.
Unless otherwise specified, all fields are restricted to 7-bit US-ASCII.

Each file consists of a number of header lines followed by a number of alignment lines.
Each line can be split into a number of fields separated by TAB (`\t`) characters.

## Header lines

Header lines are optional, and they must all appear before the first alignment line.
The first field of each header line is a three-character tag matching `@[A-Za-z][A-Za-z0-9]` defining the type of the line.

Other fields are stored in the SAM-style `TAG:VALUE` format.
The tag is a two-character string matching `[A-Za-z][A-Za-z0-9]`.
No tag can appear more than once on the same line, and the order of fields does not matter.
Some tags are required by the line type, while others are optional.

**Example:**
```txt
@HD	VN:Z:1.1
@RN	NM:7f4b28c71ceb808aebd8b8e9fe85e79d0d208ee263ffe9fcdef5ade20534ceb5
@SG	NM:7f4b28c71ceb808aebd8b8e9fe85e79d0d208ee263ffe9fcdef5ade20534ceb5	TO:e10f3b362d8a4273059d9aea38a78bd71913418c3f3c9a2b5ea44e86de2c1181
@TL	NM:e10f3b362d8a4273059d9aea38a78bd71913418c3f3c9a2b5ea44e86de2c1181	TO:1f133f116e8dd98fc07a647a8954038c2bcf07a45759ba94718471fe34ed7a7c
```

### File headers

File headers start with tag `@HD`.
They may contain any number of optional fields.

The following tags are known:

|Tag |Description|
|:--:|:----------|
|`VN`|Version number (e.g. `1.1`; only one allowed in the file)|

### Reference name

The graph the sequences were aligned to can be identified using a reference name line.
A reference name line starts with tag `@RN` and contains an `NM` field with a stable graph name.
Pggname stable graph names are SHA-256 hashes of the canonical GFA representation of the graph, printed in lower case hex.
There can be only one reference name line in a file.

The following tags are known:

|Tag |Description|
|:--:|:----------|
|`NM`|Stable name of the reference graph (required)|

### Graph relationships

If the sequences were aligned to graph A, which is a subgraph of B, graph B is also a valid reference for the alignments.
If there is a known coordinate translation from graph B to graph C, graph C can also be used as a reference after translating the coordinates.
Subgraph (`@SG`) and translation (`@TL`) lines can used to describe such relationships between reference graphs.

A subgraph line contains the name of the subgraph in an `NM` field and the name of the supergraph in a `TO` field.
A translation line contains the name of the source graph in an `NM` field and the name of the destination graph in a `TO` field.
There may be any number of subgraph and translation lines.

The following tags are known:

|Tag |Description|
|:--:|:----------|
|`NM`|Stable name of the subgraph or the source graph (required)|
|`TO`|Stable name of the supergraph or the destination graph (required)|

## Alignment lines

Each alignment line has 12 mandatory fields.
Missing values in fields 3 to 11 are indicated by character `*`.

|Field|Type|Description|
|----:|:--:|:----------|
|1    |`Z` |Query sequence name|
|2    |`i` |Query sequence length|
|3    |`i` |Query start (0-based; closed)|
|4    |`i` |Query end (0-based; open)|
|5    |`A` |Strand relative to the path: `+` or `-`|
|6    |`Z` |Target path|
|7    |`i` |Target path length|
|8    |`i` |Start position on the target path (0-based, closed)|
|9    |`i` |End position on the target path (0-based, open)|
|10   |`i` |Number of matches|
|11   |`i` |Number of matches, mismatches, insertions, and deletions|
|12   |`i` |Mapping quality (0-255; 255 or `*` for missing)|

**Example with GFA walks:**
```txt
read1 	6 	0 	6 	+ 	>2>3>4 	12 	2 	8 	6 	6 	60 	ds:Z::6
read2 	7 	0 	7 	+ 	>2>5>6 	11 	1 	8 	7 	7 	60 	ds:Z::7
read3 	7 	0 	7 	* 	* 	* 	* 	* 	* 	* 	255	ds:Z:+GATTACA
```

**Example with rGFA stable coordinates:**
```txt
read1 	6 	0 	6 	+ 	chr1 	17 	7 	13 	6 	6 	60 	ds:Z::6
read2 	7 	0 	7 	+ 	>chr1:5-8>foo:8-16 	11 	1 	8 	7 	7 	60 	ds:Z::7
read3 	7 	0 	7 	* 	* 	* 	* 	* 	* 	* 	255	ds:Z:+GATTACA
```

### Query sequence name

Query sequence names must follow SAM conventions.
A name may contain any printable ASCII characters in the range `[!-~]`, except `@`.
This allows distinguishing header lines from alignment lines.

### Target path

The target path in field 6 can be specified in three ways:

1. Walk over oriented GFA segments specified using their identifiers (first example).
2. Walk over oriented GFA segments specified using their stable rGFA coordinates (`read2` in the second example).
3. Name of a stable sequence used in rGFA coordinates (`read1` in the second example).

This can be formalized with the following grammar:

```txt
<path>       <- <stableId> | <orientIntv>+
<orientIntv> <- ('>' | '<') (<segId> | <stableIntv>)
<stableIntv> <- <stableId> ':' <start> '-' <end>
```
Here:

* `stableId` is the name of the stable sequence the GFA segment is derived from, specified in tag `SN` of the corresponding S-line.
* `orientIntv` is an oriented interval, with `>` denoting forward orientation and `<` reverse orientation.
* `segId` is the identifier of a GFA segment in field 2 of the corresponding S-line.
* `stableIntv` defines a GFA segment or walk by its stable rGFA coordinates.
* `start` is the (0-based, closed) start position on the forward strand of the sequence specified by `stableId`.
* `end` is the (0-based, open) end position on the forward strand of the sequence specified by `stableId`.

When stable rGFA coordinates are used, adjancent intervals on the same sequence may be merged into a single interval.
If the entire target path is a single interval on a stable sequence, it may be specified by `stableId`.
Fields 7 to 9 are then given in terms of the entire stable sequence.

If field 5 is `-`, the actual target path is the reverse of what is specified in field 6.
If the path was given as a `stableId`, the interval defined by fields 8 and 9 is on the forward strand, and the target path is the reverse complement of that.
If the path was given as a sequence of `orientedIntv`, their order is reversed and the orientation of each `orientedIntv` is flipped.

### Optional fields

Optional fields are typed and stored in the SAM-style `TAG:TYPE:VALUE` format.
The tag is a two-character string matching `[A-Za-z][A-Za-z0-9]`.
No tag can appear more than once on the same line, and the order of the optional fields does not matter.

The following types are currently supported:

|Type|Description|
|:--:|:----------|
|`A` |Printable character in `[!-~]`|
|`Z` |String of printable characters and spaces (`[ !-~]*`)|
|`i` |Signed 64-bit integer|
|`f` |Double-precision floating point number|
|`b` |Boolean value, with `1` for true and `0` for false|

### Difference string

Difference strings represent an edit script that transforms the given interval of the target path to the given interval of the query sequence.
They are stored as an optional field `ds` of type `Z` (since version 1.1).
Version 1.0 files use tag `cs` instead.

A difference string is a concatenation of edit operations.
Some operations have a long form with target bases and a short form without them.

|Operation|Regex   |Description|
|:-------:|:------:|:----------|
|`=`      |`[ACGTN]+`|Matching sequence|
|`:`      |`[0-9]+`|Number of matching bases|
|`*`      |`[ACGTNacgtn][ACGTNacgtn]`|Mismatch as (target base, query base)|
|`?`      |`[ACGTNacgtn]`|Mismatch as the query base (since version 1.1)|
|`+`      |`[ACGTNacgtn]+`|Insertion as the unaligned query bases|
|`-`      |`[ACGTNacgtn]+`|Deletion as the unaligned target bases|
|`!`      |`[0-9]+`|Deletion as the number of unaligned target bases (since version 1.1)|
|`~`      |`[ACGTNacgtn]{2}[0-9]+[ACGTNacgtn]{2}`|Intron length and splice signal|

### Other defined optional fields

|Tag |Type|Description|
|:--:|:--:|:----------|
|`AS`|`i` |Alignment score|
|`bq`|`Z` |Base quality string; must have the same length as the query sequence|
|`cg`|`Z` |CIGAR string describing the alignment|
|`fn`|`Z` |Name of the next fragment (for paired alignments; cannot be used with `fp`)|
|`fp`|`Z` |Name of the previous fragment (for paired alignments; cannot be used with `fn`)|
|`pd`|`b` |This alignment and its pair (specified by `fn` or `fp`) are properly paired|

## Version history

### GAF version 1.1

The first GAF version with a proper specification.

Version 1.1 introduces a new difference string field with tag `ds` and mismatch / deletion operations without reference bases.
These operations allow converting other formats to GAF without having a reference graph.

### GAF version 1.0

Different tools had different interpretations of the GAF format.

Version 1.0 files may use all features from GAF 1.1, except for those that are explicitly marked as introduced in version 1.1.
