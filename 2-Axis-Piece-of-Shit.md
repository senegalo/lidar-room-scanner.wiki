<img src="http://i.ebayimg.com/images/i/262566077240-0-1/s-l1000.jpg" width="300">

The problem with that thing is that:

1. Not meant to hold any of our sensors so i had to tie the sonar with shoe laces and double tape the lidar.
2. Since we control 2 servos by specifying the angle and then get the distance that means we extract spherical coordinates from that system. We have then to do the hard job of transforming those coordinates back to Cartesian to get our beloved x,y,z.You can check the math [here](https://github.com/senegalo/lidar-room-scanner/blob/master/math/spherical_cartesian.pdf) 
3. Servos are not accurate or at least that's what i discovered so far. I will cover that in the servo page