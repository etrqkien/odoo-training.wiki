- Ko cần chuẩn bị
- Luân phiên

Hiệu Trung Duy Giang


Content
- Thêm trường vào model: res_config
- Thêm trường vào view
- Xử lý get_value, set_value
- Sử dụng setting

Thêm trường vào model
```
class ResConfigSettings(models.TransientModel):`
    `_inherit = 'res.config.settings'
```