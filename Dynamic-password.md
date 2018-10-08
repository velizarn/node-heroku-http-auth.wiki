Handling authentication with dynamic password

```javascript
const getDateStr = () => {
  const todayDate = new Date();
  let m = (todayDate.getMonth() + 1).toString();
  let d = todayDate.getDate().toString();
  (d.length === 1) && (d = '0' + d);
  (m.length === 1) && (m = '0' + m);
  return `${m}/${d}`;
};

// ...
const basic = auth.basic({
        realm: "Private Area"
    }, (username, password, callback) => {
        callback(username === process.env.USER_NAME && password === process.env.USER_PASSW + _dateStr);
    }
);
```