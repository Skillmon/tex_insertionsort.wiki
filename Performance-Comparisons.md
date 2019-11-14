I did a bit of benchmarking (all done with the help of [`l3benchmark`](https://ctan.org/pkg/l3experimental?lang=en) and a target duration of 5 seconds). The following shows a few of the results. In every benchmark the input was a list of integers of variable length.

# Comparison between Versions

Each version was used once with the default definition and once with the optimal definition for the integer-list case. I did no additional filtering or calculations on the data (except for removing the time offset for random inputs to create those), so the following graphs represent the raw output of `l3benchmark`.

The two different versions perform quite differently depending on the used definition for their special macro to handle input right. While for the complicated version that macro has to be applied once for every list item, the performance of that macro is not as crucial as it is in the simple version, in which it is used on every comparison.

If in the following plots there is a red dotted vertical line this means that starting from there on the complicated version is faster than the simple one and if there is a magenta rule it means that the simple version took over again.

The plots are created with commit [71f3aaa](https://github.com/Skillmon/tex_insertionsort/commit/71f3aaa7bfc436a0f911bc530ded2537312cb720).

## Optimal Definitions
### 0-80 Elements
![sorted_optimal_small plot-1](https://user-images.githubusercontent.com/8701017/68862297-7ea54e80-06ed-11ea-9ddc-eb2bcc6fe5c7.png)
![random_optimal_small plot-1](https://user-images.githubusercontent.com/8701017/68862468-c5934400-06ed-11ea-964c-2b098b318742.png)
![reverse_optimal_small plot-1](https://user-images.githubusercontent.com/8701017/68862534-e9ef2080-06ed-11ea-84e8-3d156cc2544c.png)

### 0-160 Elements
![sorted_optimal plot-1](https://user-images.githubusercontent.com/8701017/68862562-f6737900-06ed-11ea-8f83-ac80ad3b8343.png)
![random_optimal plot-1](https://user-images.githubusercontent.com/8701017/68862599-068b5880-06ee-11ea-8701-8eb04c171f8c.png)
![reverse_optimal plot-1](https://user-images.githubusercontent.com/8701017/68862627-11de8400-06ee-11ea-8a48-c19b80d6dd4e.png)
