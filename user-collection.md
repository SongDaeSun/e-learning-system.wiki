# User Collection
## Collection 설계
```
userId: String,
password: String,
name: String,
userNumber: String,
authority: String,
email: String,
createdAt: {
    type: Date,
    default: Date.now()
},
updatedAt: {
    type: Date,
    default: Date.now()
}
```

## 로직
### 학생 유저
교수님이 할당하신 강의들이 나옵니다.  
오른쪽 상단의 ...아이콘을 누르면 해당 강의의 게시물 열람페이지로 이동합니다.  
학생의 경우 오직 강의의 열람기능만을 사용할 수 있습니다.

### 교수 유저
교수님 본인이 개설한 강의들이 나옵니다.  
오른쪽 상단의 ...아이콘을 누르면 해당 강의의 게시물 열람&수정 페이지로 이동합니다.  
하단에 강의 정보 수정 및 삭제 기능을 사용할 수 있습니다.

## 기능
- 최근에 업데이트된 순서대로 강의들이 나옵니다.
- 학수번호에 의해서 강의의 썸네일 이미지가 해당 대학의 상징물로 변경됩니다.  
사용가능한 학수번호와 대학에 대한 더 자세한 정보는 아래 링크에서 확인하세요.  
