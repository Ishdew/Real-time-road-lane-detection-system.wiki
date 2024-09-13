## Goal
* Finding the essential things needed to make a robot for simulation.
* Develop a code for detecting lane lines and calculating heading line

## Components
* Raspberry pi 3 model b+
* Motor Driver
* Power Bank
* Male to male and female to female jumper wires
* Raspberry pi 5 mp camera module
* LiPo Battery 
* Robot Chassis

## Developing the code for lane detection

![Steps image](https://github.com/Ishdew/Real-time-road-lane-detection-system/blob/main/Steps.png)



### 1)Convert to HSV Color Space
convert each frame into Hue, Saturation, and Value (HSV) color space. The main advantage of doing so is to be able to differentiate between colors by their level of luminance.
<code>def convert_to_HSV(frame):
  hsv = cv2.cvtColor(frame, cv2.COLOR_BGR2HSV)
  cv2.imshow("HSV",hsv)
  return <code/>

### 2)Detect Blue Color and Edges
After converting the image into HSV color space, it's time to detect only the color we are interested about. To extract blue color from a HSV frame, a range of hue, saturation and value should be specified
    <code>def detect_edges(frame):
    lower_blue = np.array([90, 120, 0], dtype = "uint8") # lower limit of blue color
    upper_blue = np.array([150, 255, 255], dtype="uint8") # upper limit of blue color
    mask = cv2.inRange(hsv,lower_blue,upper_blue)
    edges = cv2.Canny(mask, 50, 100) 
    cv2.imshow("edges",edges)
    return edges<code/>




