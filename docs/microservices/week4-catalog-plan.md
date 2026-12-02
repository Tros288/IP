| ค่าที่ส่งใน query   | HTTP status ที่คาด | ผลตอบกลับที่คาด | เหตุผล                                                |
| :------------------ | :----------------: | :-------------: | :-------------------------------------------- |
|  `available` ไม่ส่ง   |       `200`        |  `OK-success`   | ไม่ส่งค่าจึงไม่กรอง                                |
| `available=true`    |       `200`        |  `OK-success`   | true เป็นค่าที่ Available รองรับ                   |
| `available=false`   |       `200`        |  `OK-success`   | false เป็นค่าที่ Available รองรับ                  |
| `available=yes`     |       `422`        |  `error.code`   | yes เป็นค่าที่ Available ไม่รองรับ                  |
| `available=` [ ]    |       `422`        |  `error.code`   | ส่งค่าเป็นช่องว่าง                                 |
