# Basic Operational Paradigm of a Network Sensor

## Use Cases

A Network Sensor can be described as an X3D Node that can be used in X3D scenes to achieve network connectivity for following use cases:

1. Event Distribution
2. (Re-)Setting States
3. Server Side Calculations
4. Client Side Calculations
5. and so on

Please refer to [Following Slideset](https://github.com/christoph-v/spark/blob/master/3rd-party-input/SrrTrains-v0.01/TechnicalSummary/Sms3DWeb_20180610.pdf) for details.

## Construction of a Scene Using Network Sensor(s)

The following figure explains the parts of an example scene (containing just one model and nothing else)

![Operational Paradigm of a Network Sensor](https://github.com/christoph-v/spark/blob/master/wiki-resources/figures/Operating-Paradigm-NS.jpg)

The scene author (blue) has retrieved a model from a model author (green) and must now connect the model with the Network Sensor Infrastructure.

Therefore he uses the CNSI (Common Network Sensor Interface) - e.g. with some fields like SFNode connection, SFString streamName or SFString sensorId - and the NSII (Network Sensor Infrastructure Interface) - e.g. with some fields like MFString tryLogin, MFNode addAvatar or SFInt32 sessionIdLeft - in order to

1. login the user
2. add all avatars
3. manage avatars
4. initialize all network sensors within the scene instance
5. and so on

The SNSI (Specific Network Sensor Interface) should be handled completely within the model and by employing the HNSI (Hidden Network Sensor Interface), handling the Use Cases described in the section above.

The scene author (blue) is *not interested* to know all the details of the SNSI the model author (green) is involved with.