There are multiple commonly used data types commonly used in R.  These include vectors, matrices, data.frames, and lists.  Here is a nice introduction to some of these data types:

[R Data Types](https://www.nealgroothuis.name/introduction-to-data-types-and-objects-in-r/)

The enaR package makes extensive use of the list data structure in R.  The power of batch processing model analyses builds from the idea that you can store multiple models inside a list, and then apply (apply()) one or more of the enaR functions to each element model in the list.  If you are new to the list data structure, here is a link to a brief introduction:

[List | R Tutorial](http://www.r-tutor.com/r-introduction/list)

As R is extensible, this list of data types can grow with user additions.  In fact, the R network package defines the network data type, which is the data type we use to store the network models in enaR.  You can learn more about this data type in this PDF ([R Network Vignette](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&ved=0ahUKEwiI-Mvy6OXKAhXMSyYKHa67Dd4QFggdMAA&url=http%3A%2F%2Fwww.jstatsoft.org%2Farticle%2Fview%2Fv024i02%2Fv24i02.pdf&usg=AFQjCNG0qpmtIOs4E9l_1fZL2BVIFAI9ZA&sig2=cJJqJz1UCz-PNJPK4OkfbQ)).  However, this level of understanding is not required to use enaR.