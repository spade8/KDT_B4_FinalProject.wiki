# Directory tree
[finalproject](https://github.com/YJJonatanLee/KDT_B4_FinalProject/tree/main/finalproject)   
│  
├─ [b4](https://github.com/YJJonatanLee/KDT_B4_FinalProject/tree/main/finalproject/b4)    
│ ├─ migrations  
│ ├─ static  
│ │ └─ [b4](https://github.com/YJJonatanLee/KDT_B4_FinalProject/tree/main/finalproject/b4/static/b4)  
│ │ │ ├─ [css](https://github.com/YJJonatanLee/KDT_B4_FinalProject/tree/main/finalproject/b4/static/b4/css)  
│ │ │ ├─ [img](https://github.com/YJJonatanLee/KDT_B4_FinalProject/tree/main/finalproject/b4/static/b4/img)  
│ │ │ │ ├─ [character](https://github.com/YJJonatanLee/KDT_B4_FinalProject/tree/main/finalproject/b4/static/b4/img/character)  
│ │ │ │ │ ├─ face0  
│ │ │ │ │ ├─ face1  
│ │ │ │ │ └─ face2  
│ │ │ │ └─ [icon](https://github.com/YJJonatanLee/KDT_B4_FinalProject/tree/main/finalproject/b4/static/b4/img/icon)  
│ │ │ ├─ [js](https://github.com/YJJonatanLee/KDT_B4_FinalProject/tree/main/finalproject/b4/static/b4/js)     
│ │ │ └─ [models](https://github.com/YJJonatanLee/KDT_B4_FinalProject/tree/main/finalproject/b4/static/b4/models)     
│  
├─ media  
│ ├─ background   
│ │ └─ media  
│ │ │ └─ test     
│ ├─ converted  
│ │ └─ media  
│ │ │ └─ test  
│ ├─ origin  
│ ├─ origin_img  
│ └─ test     
└─ [templates](https://github.com/YJJonatanLee/KDT_B4_FinalProject/tree/main/finalproject/templates)   
# b4
Django에서 기본적으로 제공하는 admin.py, apps.py, models.py, views.py과 media, static 폴더 등이 있다.
# static/b4
## css
각 페이지에 적용되는 css파일(bg_color.css, share.css, start.css)들이 있다.
## img
- icon
   - 디자인에 사용된 각종 이미지들을 모아놓은 폴더이다.
- chatacter
   - 생성되는 캐릭터의 레이어 이미지들을 모아놓은 폴더이다. face0, face1, face3는 얼굴 형태 별로 분리해 놓은 것이다.
## js
각 페이지에 적용되는 js파일(share.js, start.js)들이 있다.
## models
프로젝트에 사용된 모델들 모아 놓은 폴더이다.
- fronthair_mobilenetv2_0.pth: 앞머리 분류에 대해 학습된 mobilenet
- glasses_mobilenetv2-pretrained.pth: 안경 유무에 대해 학습된 mobilenet
- hairstyle_efficientnet.pth: 헤어 스타일 분류에 대해 학습된 efficientnet
# media
- background/media/test
   - 최종 이미지의 db경로이다. 각 이미지는 add_bg_id(사용자 id).png로 저장된다.
- converted/media/test
   - 생성된 캐릭터 이미지의 db경로이다. 각 이미지는 character_id(사용자 id).png로 저장된다.
- origin
   - 이미지 데이터를 송신하기위해 변환한 blob파일을 저장한다.
- origin_img
   - 전체 이미지에서 얼굴만 추출한 이미지를 저장한다.
- test
   - 이미지를 db에 저장하기 위해 임시로 저장해두는 폴더이다.
# templates
각 페이지의 html파일(bg_color.html, share_page,html, start_page.html)들이 있다.