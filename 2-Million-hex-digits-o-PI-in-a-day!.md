On the 16th of December 2023, during my school's Open Day, Pomegranate PIe ran all day and was able to compute **2,055,492 hex digits of PI**.

The coordinator was started at around 10 A.M. and then nodes were added to the cluster up to a maximum of 17. Due to instability problems, the coordinator had to be restarted multiple times during the day, and the nodes had to be connected again. It was finally stopped at around 6 P.M.

### How many threads did we use?

During peak computation, the cluster included:
- 1x 20c VM on XEON
- 1x 26c VM on XEON
- 1x 2c/4t i5 dekstop
- 1x 14c/20t i9 laptop
- 14x 4c/8t Ryzen 5 desktops (A whole computer lab!)

That's a total of **174** threads working on the same problem!

![pmgpie-worker running in the computer lab](https://github.com/carmisergio/pomegranate-pie/assets/72578196/92c419e5-20fe-444c-b3b4-87043a1280d5)

<p align="center">
    pmgpie-worker running on the lab's computers
</p>


### Converting to decimal

After the day had ended the results were converted to decimal using the `hex2dec` tool, obtaining 2,475,058 certain decimal digits.

### Results
Here are the files containing all calculated digits in hexadecimal, as well as decimal.
- [pi_hex.txt](https://github.com/carmisergio/pomegranate-pie/files/13702313/pi_hex.txt)
- [pi_dec.txt](https://github.com/carmisergio/pomegranate-pie/files/13702324/pi_dec.txt)

