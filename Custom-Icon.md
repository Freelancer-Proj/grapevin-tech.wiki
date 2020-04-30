- Tạo component trong partial/icons.
- Đặt svg vào component.
- import component vào file plugins/vuetify.js
```
icons: {
    values: {
      angular: {
        component: Angular,
      },
      newicon: {
        component: NewIcon,
      }
    }
  }
```
- import icon vào nơi mong muốn bằng cú pháp: `<v-icon>$angular</v-icon>` `<v-icon>$newicon</v-icon>`