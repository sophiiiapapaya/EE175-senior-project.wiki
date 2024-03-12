# Output with waitKey(1) and waitKey(0)
From the [doc](https://docs.opencv.org/2.4/modules/highgui/doc/user_interface.html#waitkey):

1.waitKey(0) will display the window infinitely until any keypress (it is suitable for image display).

2.waitKey(1) will display a frame for 1 ms, after which display will be automatically closed. Since the OS has a minimum time between switching threads, the function will not wait exactly 1 ms, it will wait at least 1 ms, depending on what else is running on your computer at that time.

So, if you use waitKey(0) you see a still image until you actually press something while for waitKey(1) the function will show a frame for at least 1 ms only.

# References
1. [Difference in output with waitKey(0) and waitKey(1)](https://stackoverflow.com/questions/51143458/difference-in-output-with-waitkey0-and-waitkey1)
2. https://www.tutorialspoint.com/python/python_daemon_threads.htm
3. https://github.com/SihabSahariar/Multi-threading-OpenCV-