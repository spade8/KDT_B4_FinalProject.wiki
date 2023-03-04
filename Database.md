# [Code](https://github.com/YJJonatanLee/KDT_B4_FinalProject/blob/main/finalproject/b4/models.py)
``` python
class Photos(models.Model):
   id = models.AutoField(primary_key=True)
   uuid = models.CharField(default='',max_length=100,null=True)
   origin_photo = models.ImageField(upload_to="origin",null=True)
   converted_photo = models.ImageField(upload_to="converted",null=True)
   background_color = models.CharField(default='#ffffff',max_length=10,null=True)
   background_photo = models.ImageField(upload_to="background",null=True)
```
# Attribute
| 이름 | 설명 |
|--|--|
| id | 사용자 구분을 위한 id 값 |
| uuid | 사용자 구분을 위한 uuid 값 |
| origin_photo | 사용자가 입력한 이미지 |
| converted_photo | 생성한 이미지 |
| background_color | 사용자가 선택한 배경색 |
| background_photo | 최종 이미지 |