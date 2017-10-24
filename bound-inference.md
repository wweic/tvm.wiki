[This commit](https://github.com/dmlc/tvm/blob/c5395a1f84f01c69d17ad73f88a5de9daf1a0620/src/schedule/bound.cc) is most clear about what bound inference is doing.

If we only need symbolic expression of loop bounds, I think `PassDown` is sufficient. Need to figure out what `PassUp` does additionally.