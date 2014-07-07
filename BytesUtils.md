This class provided static methods to convert byte array to String, String to byte array, int to byte array, byte array to binary representation.

**Convert byte array to String**
```java
    byte[] array = new byte[]{0x20,0x30,0x40};

    System.out.println(BytesUtils.bytesToString(array));
    // display "20 30 40"

    System.out.println(BytesUtils.bytesToStringNoSpace(array));
    // display "203040"
```

**Convert String to byte array**<br/>
Each byte must have two hex digits.
```java
    String bytes = "04 12 34";
    byte[] array = BytesUtils.fromString(bytes);
```

**Convert Int/Integer to byte array**<br/>
Return an array of 4 bytes
```java
    int val = 1;
    byte[] array = BytesUtils.toByteArray(val); // return [0x00,0x00,0x00,0x01]
```

**Convert byte array to int**<br/>
```java
    byte[] array = new byte[]{0x01,0x00};
    int val = BytesUtils.byteArrayToInt(array); // return 256
    int val = BytesUtils.byteArrayToInt(array,0,1); // return 1  
```