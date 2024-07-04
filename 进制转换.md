### 16进制转二进制

```javascript
function hexToBin(hex) {
    return parseInt(hex, 16).toString(2).padStart(8, '0');
}

console.log(hexToBin("10"));  // 输出 "00010000"
```

### 二进制转十进制
```javascript
function binToDec(bin) {
    // bin 是八位数
    return parseInt(bin, 2);
}

console.log(binToDec("1010"));  // 输出 10
```

### 16进制排序
```javascript
// 先转成十进制在排序
array.sort((a, b) => parseInt(a, 16) - parseInt(b, 16))
```

