The requests themselves should be specified here. The data part of a message is separated into 2 parts: data descriptor and data body.

The descriptor is an integer value which tells the GDS info about how the data body should be interpreted. Values should be in the range of `[0..12]`. The meaning and the description can be seen in the following table (ACK stands for `acknowledgment` - their meanings and purpose will be described later):

| Value | Data body interpretarion | Processing module |
| ----: | :------ | ------- |
|   0   | Connection   |      |
|   1   | Connection ACK |      |
|   2   | Event   |        |
|   3   | Event ACK   |        |
|   4   | Attachment request   |       |
|   5   | Attachment request ACK   |      |
|   6   | Attachment response   |      |
|   7   | Attachment response ACK   |      |
|   8   | Event documents    |       |
|   9   | Event documents ACK   |       |
|  10   | Query request  | [[DQS Module]] |
|  11   | Query request ACK   |  [[DQS Module]] |
|  12   | Next Query Page request |          |