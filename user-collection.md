# User Collection
## Collection 설계
```
userId: String,       //user의 ID값입니다. 
password: String,     //user의 password 값입니다. SHA256으로 암호화 된 내용이 저장됩니다.
name: String,         //user의 이름입니다.
userNumber: String,   //학번/교번입니다.
authority: String,    //학생 OR 교수인지 여부가 저장됩니다.
email: String,        //email입니다.
createdAt: {          //유저 계정이 생성된 시간입니다. 
    type: Date,
    default: Date.now()
},
updatedAt: {          //유저 계정이 수정된 가장 최근 시간입니다. 유저 프로필을 변경하면 갱신됩니다.
    type: Date,
    default: Date.now()
}
```

## 미리 삽입된 데이터
### 학생 계정
ID : student1  
password : student123  

ID : student2  
password : student234  

ID : student3  
password : student345  

### 교수 계정
ID : prof1  
password : prof123  

ID : prof2  
password : prof234  

ID : prof3  
password : prof345  

## Collection간의 relation
다른 Collection에서는 주로 userId의 값을 저장해둡니다.