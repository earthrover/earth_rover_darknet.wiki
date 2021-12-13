# Visualize filters and feature maps
## Filters
To visualize the filters the following command can be used:

```console
earth@er001:~/libs/darknet$ ./darknet visualize "cfg_file" "weights_file"
```

This command will print and save in your computer the filters produced by the convolutional layers of your network architecture.

## Feature maps
To visualize the feature maps it is necessary to uncomment some [lines](https://github.com/AlexeyAB/darknet/blob/master/src/network_kernels.cu#L119-L136) of code in the file network_kernels.cu (darknet->src->network_kernels.cu). To get the feature maps after uncommenting these lines you just need to run the darknet command to test the detector:

```console
earth@er001:~/libs/darknet$ ./darknet detector test "data_file" "cfg_file" "weights_file" "image"
```
IMPORTANT: Only uncomment these lines when you need the feature maps and comment them when you are going to use the detector.

# Transfer learning
## Create weights file
To create a weights file from one of your networks to use it as starting weights you can use the following command:

```console
earth@er001:~/libs/darknet$ ./darknet partial "cfg_file" "weights_file" "output_file" "number_layers"
```