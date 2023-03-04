# 모델 서빙
## [views.py](https://github.com/YJJonatanLee/KDT_B4_FinalProject/blob/main/finalproject/b4/views.py)
* 해당 파일에는 헤어스타일(hair_style), 앞머리 스타일(front_hair_style), 안경 유무(glasses_style)에 대한 모델이 서빙되어 있다.
* 각 모델에 대한 설명은 [Models](https://github.com/YJJonatanLee/KDT_B4_FinalProject/wiki/Models)에서 확인할 수 있다.
* 예시 코트(헤어 스타일 분류)
```python

def hair_style(image):
    model = torchvision.models.efficientnet_b0(weights=None)
    model.classifier = nn.Linear(in_features=1280, out_features=11)
    dir = os.path.dirname(os.path.realpath(__file__)).replace('\\', '/') + '/static/b4/models/hairstyle_efficientnet.pth'
    model.load_state_dict(torch.load(dir, map_location = 'cpu'))

    preprocess = transforms.Compose([
        transforms.Resize((210, 280)),
        transforms.ToTensor(),
        transforms.Normalize([0.485, 0.456, 0.406], [0.229, 0.224, 0.225])
    ])

    image_tensor = preprocess(image)
    image_tensor = image_tensor.unsqueeze_(0)

    model.eval()

    output = model(image_tensor)
    _, pred = torch.max(output, 1)

    labels = ['bald','braided','bun','long','longwave','medium','mediumwave','pigtails','ponytail','short','shortwave']

    return labels[pred]
```



# Start page & Loading page
## [views.py](https://github.com/YJJonatanLee/KDT_B4_FinalProject/blob/main/finalproject/b4/views.py)
### start_page
* start_page에서는 face_recognition, hair_style, glasses_style, front_hair_style함수로부터 얻은 특징들을 result라는 딕셔너리로 정리하고 create_character 함수로 캐릭터를 생성하는 일을 한다.
 face_recognition를 통해 얼굴 비율, 표정, 머리색, 얼굴색, 얼굴 크롭 위치, 얼굴 존재 여부를 알 수 있다.
```python
face_box=(0,0,0,0)
result['face_lenth'], result['emotion'], result['hair_color'], result['face_color'], face_box, exist = face_recognition(img_path)

```
* 얼굴이 존재할 경우(exist == 1)에만 사용자로부터 받아온 이미지를 face_box크기만큼 크롭하고 hair_style, glasses_style, front_hair_style를 통해 헤어 스타일, 안경 유무, 앞머리 스타일에 대한 정보를 받아온다. 이후  create_character를 통해 캐릭터를 생성한다.
```python
if exist == 1:
	image = Image.open(img_path).crop(face_box).convert('RGB')
	image.save('media/origin_img/img.png')
	# 헤어스타일 모델 적용 결과
	result['hair_style'] = hair_style(image)
	# 안경 모델 적용 결과
	result['eye'] = glasses_style(image)
	# 앞머리 스타일 모델 적용 결과
	result['front_hair_style'] = front_hair_style(image)
	create_character(result, id)
```
### change_color
* 생성된 캐릭터의 머리색, 피부색을 변경하는 함수이다.
* 각 픽셀들을 돌면서 피부색, 피부 그림자색, 머리색, 머리 그림자색, 머리 하이라이트 색을 변경한다.
```python
px = image.load()
for i in range(0, 640):
	for j in range(0, 820):
		if px[i, j]==(255, 224, 189, 255): # 피부색 변경
			px[i, j] = face_color[0]
		elif px[i, j] == (255, 205, 148, 255): # 피부 그림자색 변경
			px[i, j] = face_color[1]
		elif px[i, j] == (118, 83, 57, 255): # 머리색 변경
			px[i, j] = hair_color
		elif px[i, j] == (76, 45, 23, 255) or px[i, j] == (69, 49, 34, 255): # 머리 그림자색 변경
			px[i, j] = (hair_color[0]-30, hair_color[1]-30, hair_color[2]-30)
		elif px[i, j] != (0, 0, 0, 0) and px[i, j] != (0, 0, 0, 255): # 머리 하이라이트 색 변경
			px[i, j] = (hair_color[0]+30, hair_color[1]+30, hair_color[2]+30)
```
### add_bg_color
* 배경색을 설정하는 함수이다.
* 배경색 이미지에 생성된 캐릭터를 복사하는 방식을 활용하였다.
```python
color = ImageColor.getcolor(color_hex, "RGB")
character=Image.open(character_url[1:])
data = np.zeros([820, 640, 3], dtype=np.uint8)
data[:,:] = color
image = Image.fromarray(data, 'RGB')
image.paste(character,(0,0),character)
```
### create_character
* '/static/b4/img/character/'폴더에서 필요한 레이어들을 불러와 순서대로 합치는 함수이다.
* change_color를 통해 교복과 표정 레이어와 합치기 전 캐릭터의 색상을 변경한다.
* 예시 코드(얼굴 생성)
```python
face = Image.open(dir+char_path+'/face'+result['face_lenth']+'_0.png') # 얼굴 이미지 불러오기
face_shadow = Image.open(dir+char_path+'/face'+result['face_lenth']+'_1.png') # 얼굴 그림자 이미지 불러오기
face.paste(face_shadow,(0,0),face_shadow) # 얼굴 이미지에 얼굴 그림자 이미지 복사
```
### color_picker
* 이미지에서 헤어와 피부색을 뽑아오는 함수이다.
* 7X7크기의 픽셀들의 색상 평균을 구한다.
```python
px = image.load()
a = [-3, -2, -1, 0, 1, 2, 3]
n=0
R,G,B= 0, 0, 0
for i in a:
	xx=x+i
	if xx>=0 and xx<image.size[0]:
		for j in a:
			yy=y+j
			if yy>=0 and yy<image.size[1]:
				n+=1
				R+=px[xx, yy][0]
				G+=px[xx, yy][1]
				B+=px[xx, yy][2]
if n==0: n=1
# 리턴 값:  (R//n+1, G//n+1, B//n+1)
```
### face_color_picker
* color_picker에서 뽑아온 평균 색을 미리 지정해 놓은 9가지 피부색과 비교하여 가장 가까운 색을 피부색으로 설정하는 함수이다.
* 9가지색으로 지정하여 피부색이 이상한 색(초록, 파랑 등)으로 나오는 것을 막고자 하였다. 
```python
color = [[(255, 243, 219), (255, 232, 190)], [(254, 230, 218), (252, 215, 199)], [(255, 238, 220), (254, 224, 188)], [(255, 224, 189),(255, 204, 148)], [(255, 208, 188), (231, 175, 150)], [(255, 209, 157), (234, 186, 132)], [(233, 185, 149), (215, 159, 120)], [(165, 114, 87) ,(140, 89, 62)], [(175, 127, 89), (150, 102, 66)]]
idx=0
err=765
for i in range(9):
	a = abs(rgb[0]-color[i][1][0])+abs(rgb[1]-color[i][1][1])+abs(rgb[2]-color[i][1][2])
	if err>a:
		err=a
		idx=i
# 리턴 값: color[idx]
```
### face_recognition
* 네이버 api를 활용하여 얼굴 비율, 표정, 얼굴 위치, 머리 위치, 얼굴 크롭 위치를 찾는 함수이다.
* hair_color, face_color은 api를 통해 구한 얼굴과 머리 위치 좌표와 color_picker, face_color_picker함수를 활용하여 구한다.
* exist는 얼굴 인식 유무를 나타내는 것으로 exist가 0일 경우 default값을 반환하여 오류가 나는 것을 방지하고자 하였다.
* 자세한 api사용법은 NAVER Developers에서 확인할 수 있다.
* 네이버 api 사용
```python
client_id = settings.NAVER_API
client_secret = settings.NAVER_SECRET
url = "https://openapi.naver.com/v1/vision/face"
files = {'image': open(img_path, 'rb')}
headers = {'X-Naver-Client-Id': client_id, 'X-Naver-Client-Secret': client_secret }
response = requests.post(url, files=files, headers=headers)
rescode = response.status_code
```
* 예시 코드(표정 추출)
```python
if(rescode==200):
	json_object  =  json.loads(response.text)
	emotion_r = json_object['faces'][0]['emotion']['value']
	if emotion_r in ['angry', 'disgust']:
		emotion = '2'
	elif emotion_r in ['fear', 'sad']:
		emotion = '3'
	elif emotion_r == 'surprise':
		emotion = '1'
	elif emotion_r == 'smile':
		emotion = '4'
```
## [start.js](https://github.com/YJJonatanLee/KDT_B4_FinalProject/blob/main/finalproject/b4/static/b4/js/start.js) & [start.css](https://github.com/YJJonatanLee/KDT_B4_FinalProject/blob/main/finalproject/b4/static/b4/css/start.css)
### 시작페이지  
* API를 사용하여 웹캠을 구현 가능하도록 하는 함수이다.
```javascript
navigator.mediaDevices.getUserMedia({ video: true }).then(stream => {
    video.srcObject = stream;
});
```
* 처음 화면 or 카메라버튼 클릭 시 스트리밍 중인 화면이 나오게 하는 함수이다.
```javascript
let count = 0;

function camera() {
    if (camera_btn.innerText === '촬영') {
        gallery_check=true;
        canvas.width = video.videoWidth;
        canvas.height = video.videoHeight;
        context.drawImage(video, 0, 0);
        const imageData = canvas.toDataURL('image/png');
        image.src = imageData;
        camera_btn.innerText = '재촬영';
        guideline.style.display = "none";
        video.style.direction = 'none';

        image.style.display = "block";
        count++;


    } else if (camera_btn.innerText === '재촬영' || camera_btn.innerText === '카메라') {
        camera_btn.innerText = '촬영';
        guideline.style.display = "block";
        video.style.direction = 'block';

        image.style.display = "none";

    }
}
});
```

* 스크린샷을 지원하는 함수이다.
```javascript
document.getElementById('fileinput').addEventListener('change', function (evt) {
    if(evt.target.value == "" && count===0) {
        alert("취소");
        gallery_check=false;
    }
    else{
        gallery_check=true;
        count++;
    }

    var tgt = evt.target || window.event.srcElement,
        files = tgt.files;
    if (FileReader && files && files.length) {
        var fr = new FileReader();
        fr.onload = function () {
            document.getElementById('image').src = fr.result;
        }
        fr.readAsDataURL(files[0]);
    }

});
```

### 페이지 이동(시작->로딩)
* 사진이 선택되었는지 확인하고 classList.add/remove를 활용하여 화면 전환 효과를 주었다.
* javascript
```javascript
document.querySelector('.main').classList.add('display-none');
document.querySelector('.main2').classList.remove('display-none');
```
* css
```css
.display-none {
	display: none;
}
```
### 로딩페이지
* javascript - 텍스트 애니메이션
```javascript
const text = document.querySelector(".str");
const letters = ["촬영 시작합니다.", "앞에 봐주세요~", "얼굴 살짝만 왼쪽으로", "한 번 더 찍을게요."];
const speed = 200;
let i = 0;
// 타이핑 효과
const typing = async () => {
	const letter = letters[i].split("");
	while (letter.length) {
		await wait(speed);
		text.innerHTML += letter.shift();
	}
	await wait(400);
	remove();
}
// 글자 지우는 효과
const remove = async () => {
	const letter = letters[i].split("");
	while (letter.length) {
		await wait(speed);
		letter.pop();
		text.innerHTML = letter.join("");
	}
	i = !letters[i + 1] ? 0 : i + 1;
	typing();
}
// 딜레이 기능
function wait(ms) {
	return new Promise(res => setTimeout(res, ms))
}
```
* javascript - FormData
* UUID를 생성하고 입력받은 이미지를 Blob형태로 저장하여 FormData폼 형태로 전송한다.
```js
let  uuid  =  generateUUID();
var imageSrc = document.getElementById('image').src;
var binary = atob(imageSrc.split(',')[1]);
var array = [];
for (var i = 0; i < binary.length; i++) {
	array.push(binary.charCodeAt(i));
}

const formData = new FormData();
formData.append('camera-image', new Blob([new Uint8Array(array)], { type: 'image/png' }));
formData.append('uuid-test',uuid);
fetch('/start/', {
	method: 'POST',
	body: formData
});
```
* css - 로딩바
```css
.progress-bar {
	width: 100%;
	height: 100%;
	background: rgb(80, 120, 241);
	overflow: hidden;
	animation: loading 6s linear;
}
@keyframes loading {
	0% {
		width: 0%;
	}
	100% {
		width: 100%;
	}
}
```
# Share page
## 이미지 저장
### [views.py](https://github.com/YJJonatanLee/KDT_B4_FinalProject/blob/main/finalproject/b4/views.py)
```python
def file_download(request: HttpResponse, id: int) -> HttpResponse:
	photo = get_object_or_404(Photos, id = id)
	url = photo.background_photo.url[1:]
	file_path = urllib.parse.unquote(url)
	if os.path.exists(file_path):
		file_type = 'image/png'
		binary_file = open(file_path, 'rb')
		response = HttpResponse(binary_file.read(), content_type=file_type)
		response['Content-Disposition'] = 'attachment; filename=네모네모.png'
		return response
	else:
		message = '알 수 없는 오류가 발행하였습니다.'
		return HttpResponse("<script>alert('"+ message +"');history.back()'</script>")
```
* [share_page.html](https://github.com/YJJonatanLee/KDT_B4_FinalProject/blob/main/finalproject/templates/share_page.html)
```html
<a  href="{% url 'download' p.id %}" download="네모네모.png"><img class="save" ... ></a>
```
* [urls.py](https://github.com/YJJonatanLee/KDT_B4_FinalProject/blob/main/finalproject/config/urls.py)
```python
urlpatterns = [
	...
	path('share/download/<int:id>', views.file_download, name='download'),
]
```
## 공유하기

* django social share를 활용하여 facebook, twitter, 링크 복사를 구현하였다.
### [settings.py](https://github.com/YJJonatanLee/KDT_B4_FinalProject/blob/main/finalproject/config/settings.py)
```python
INSTALLED_APPS = [
	...
	'django_social_share',
]
```
### [share_page.html](https://github.com/YJJonatanLee/KDT_B4_FinalProject/blob/main/finalproject/templates/share_page.html)
```html
{% load social_share %}
<div class="share_btn1">
	<!-- facebook -->
	{% post_to_facebook object_or_url '<img class="facebook" ... >' %}
	<!-- twitter -->
	{% post_to_twitter '새로운 글!' post.get_absolute_url '<img class="twitter" ... >' %}
	<!-- 링크 복사 -->
	{% copy_to_clipboard object_or_url '<img class="link" ... >'%}
	{% add_copy_script %}
</div>
```
# Color chage page
## DB 저장
### [views.py](https://github.com/YJJonatanLee/KDT_B4_FinalProject/blob/main/finalproject/b4/views.py)
* uuid를 통해 해당 db를 불러오고 변경된 색상과 이미지를 저장한다.
```python
photo = Photos.objects.filter(uuid = uuid)
id=photo[0].id
character_url=photo[0].converted_photo.url

# 배경색 선택
if request.method == 'POST':
	color=request.POST.get('color')
	if color:
		photo.update(background_color=color)
	else:
		color = '#ffffff'
	# 이미지 저장
	add_bg_color(photo[0],character_url, color, id)
```
### [bg_color.html](https://github.com/YJJonatanLee/KDT_B4_FinalProject/blob/main/finalproject/templates/bg_color.html)
```html
<form action="{% url 'color' p.uuid %}" method="POST">
{% endfor %}
{% csrf_token %}
	<!-- 배경색 선택 버튼 -->
	<div class="color_btn1">
		<input type="radio" name="color" id="0" value="#ffa3a3" class="color" onclick="changeBg(this.value)" />
		<label for="0" style="background-color:#ffa3a3;"></label>
		...
	</div>
	...
</form>
```
## 배경색 변경
### [bg_color.html](https://github.com/YJJonatanLee/KDT_B4_FinalProject/blob/main/finalproject/templates/bg_color.html)
```html
<script language="javascript">
	function changeBg(color) {
		document.querySelector(".bg_img").style.backgroundColor = color;
	}
</script>
```