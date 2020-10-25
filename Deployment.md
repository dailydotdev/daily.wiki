# Resources

Choosing the right resources for a NodeJS service is not as easy as you might think.

Recently, I discovered that although CPU utilization and memory consumption were low my node services still had performance pikes.
After debugging and looking at traces, I decided to tweak the resources, and finally, I was able to find the sweet spot of minimum resources that cause no spikes.

For the time being, I haven't observed this issue with my Go services. They're pretty stable although they don't have many resources allocated.

### Conclusion

When introducing a new node service, we have to validate that its resources are correctly set to prevent spikes.


# References

* [10 most common mistakes using kubernetes](https://blog.pipetail.io/posts/2020-05-04-most-common-mistakes-k8s/) - A handy guide for defining Kubernetes deployment. Many of the solutions there are implemented here.