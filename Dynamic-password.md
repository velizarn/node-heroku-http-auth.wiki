Handling authentication with dynamic password

```javascript
const {
  USER_NAME,
  USER_PASSW
} = process.env;

// ...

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
        callback(username === USER_NAME && password === USER_PASSW + _dateStr);
    }
);
```

Then every time user is requested to enter his password the user should enter also the required dynamic parameter to the password.