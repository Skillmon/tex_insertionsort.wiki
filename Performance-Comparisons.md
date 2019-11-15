I did a bit of benchmarking (all done with the help of [`l3benchmark`](https://ctan.org/pkg/l3experimental?lang=en) and a target duration of 5 seconds). The following shows a few of the results. In every benchmark the input was a list of integers of variable length.

# Contents

- [Comparison between Versions](#cmpversions)
  - [Optimal Definitions](#cmpversions:opt)
    - [0-80 Elements](#cmpversions:opt:80)
    - [0-160 Elements](#cmpversions:opt:160)
  - [Default Definitions](#cmpversions:def)
    - [0-80 Elements](#cmpversions:def:80)
    - [0-160 Elements](#cmpversions:def:160)
- [Comparison with `lambda.sty` and `l3sort`](#cmpothers)
  - [0-80 Elements](#cmpothers:80)
  - [0-320 Elements](#cmpothers:320)




# Comparison between Versions<a name="cmpversions"/>

Each version was used once with the default definition and once with the optimal definition for the integer-list case. I did no additional filtering or calculations on the data (except for removing the time offset for random inputs to create those), so the following graphs represent the raw output of `l3benchmark`.

The two different versions perform quite differently depending on the used definition for their special macro to handle input right. While for the complicated version that macro has to be applied once for every list item, the performance of that macro is not as crucial as it is in the simple version, in which it is used on every comparison.

If in the following plots there is a red dotted vertical line this means that starting from there on the complicated version is faster than the simple one and if there is a magenta rule it means that the simple version took over again.

## Optimal Definitions<a name="cmpversions:opt"/>

The plots in this section are created with commit [71f3aaa](https://github.com/Skillmon/tex_insertionsort/commit/71f3aaa7bfc436a0f911bc530ded2537312cb720).

### 0-80 Elements<a name="cmpversions:opt:80"/>
![sorted_optimal_small plot-1](https://user-images.githubusercontent.com/8701017/68862297-7ea54e80-06ed-11ea-9ddc-eb2bcc6fe5c7.png)
![random_optimal_small plot-1](https://user-images.githubusercontent.com/8701017/68862468-c5934400-06ed-11ea-964c-2b098b318742.png)
![reverse_optimal_small plot-1](https://user-images.githubusercontent.com/8701017/68862534-e9ef2080-06ed-11ea-84e8-3d156cc2544c.png)

### 0-160 Elements<a name="cmpversions:opt:160"/>
![sorted_optimal plot-1](https://user-images.githubusercontent.com/8701017/68862562-f6737900-06ed-11ea-8f83-ac80ad3b8343.png)
![random_optimal plot-1](https://user-images.githubusercontent.com/8701017/68862599-068b5880-06ee-11ea-8701-8eb04c171f8c.png)
![reverse_optimal plot-1](https://user-images.githubusercontent.com/8701017/68862627-11de8400-06ee-11ea-8a48-c19b80d6dd4e.png)

## Default Definitions<a name="cmpversions:def"/>
### 0-80 Elements<a name="cmpversions:def:80"/>
![sorted_default_small plot-1](https://user-images.githubusercontent.com/8701017/68871170-5244fe80-06fc-11ea-987b-a60bad9b1ded.png)
![random_default_small plot-1](https://user-images.githubusercontent.com/8701017/68871212-625cde00-06fc-11ea-9a05-ec4dfdefe9c4.png)
![reverse_default_small plot-1](https://user-images.githubusercontent.com/8701017/68871253-6be64600-06fc-11ea-8931-50a88aa67bc9.png)

### 0-160 Elements<a name="cmpversions:def:160"/>
![sorted_default plot-1](https://user-images.githubusercontent.com/8701017/68871292-7c96bc00-06fc-11ea-8576-6b3d3a1af72c.png)
![random_default plot-1](https://user-images.githubusercontent.com/8701017/68871314-87515100-06fc-11ea-8c18-992d96b75c1c.png)
![reverse_default plot-1](https://user-images.githubusercontent.com/8701017/68871354-920be600-06fc-11ea-846a-438e2f6b19ac.png)

# Comparison with `lambda.sty` and `l3sort`<a name="cmpothers"/>

In this section I show a few comparisons with [`lambda.sty`](https://ctan.org/pkg/lambda-lists) (version from 1990-02-12) and [`l3sort` from `expl3`](https://ctan.org/pkg/expl3) (version from 2019-11-07). The used `insertionsort` version is of commit [591bb10](https://github.com/Skillmon/tex_insertionsort/commit/591bb10e6bdb20bb0c8d87b204527c4f9ea14b69), using the simple version with optimal definition for integers.

Though `lambda.sty` performs much worse than the other two on unsorted input it has the huge advantage of being fully expandable.

Red dotted lines mark the number of elements from which onwards `l3sort` is faster than `insertionsort`.

## 0-80 Elements<a name="cmpothers:80"/>

![sorted_small plot-1](https://user-images.githubusercontent.com/8701017/68942044-c4265200-07a7-11ea-96ba-6434ca5c682d.png)
![random_small plot-1](https://user-images.githubusercontent.com/8701017/68942060-cee0e700-07a7-11ea-975c-be8b3cce9671.png)
![reverse_small plot-1](https://user-images.githubusercontent.com/8701017/68942086-dacca900-07a7-11ea-80c2-c13b030d1c76.png)

## 0-320 Elements<a name="cmpothers:320"/>

![sorted plot-1](https://user-images.githubusercontent.com/8701017/68942134-03ed3980-07a8-11ea-9b55-a29285d86ee0.png)
![random plot-1](https://user-images.githubusercontent.com/8701017/68942161-19626380-07a8-11ea-9ba4-8f24e55173bf.png)
![reverse plot-1](https://user-images.githubusercontent.com/8701017/68942174-23846200-07a8-11ea-965b-08adb7c87f4f.png)
