# Course Collection
## Collection 설계
```
courseName: String,       //과목이름
courseNumber: String,     //학수번호
classNumber: String,      //분반
year: Number,             //개설년도
semester: String,         //학기 - 1학기, 여름학기, 2학기, 겨울학기
professor: String,        //담당 교수 - userId값이 들어간다.
students: [String],       //수강 학생들 - userId값들이 들어간다.

bulletins: {[             //게시물 정보 list
    Id: String,           //게시물 ID - uuidv4로 랜덤한 문자열이 들어간다.
    type: String,         //게시물 종류 선택 - 안내사항, 과제
    announce: Boolean,    //공지사항인지 아닌지 결정
    title: String,        //게시물 제목
    content: String,      //게시물 내용
    createdAt: {          //게시물이 생성된 시간입니다. 
        type: Date,
        default: Date.now()
    },
    updatedAt: {          //게시물이 수정된 가장 최근 시간입니다. 게시물 정보를 변경하면 갱신됩니다.
        type: Date,
        default: Date.now()
    }
]},

createdAt: {          //과목이 생성된 시간입니다. 
    type: Date,
    default: Date.now()
},
updatedAt: {          //과목이 수정된 가장 최근 시간입니다. 과목 정보나 게시물 정보를 변경하면 갱신됩니다.
    type: Date,
    default: Date.now()
}
```
## Collection간의 relation
```
professor: String,        //User Collection의 userId값이 들어간다.
students: [String],       //User Collection의 userId값들이 들어간다.
```