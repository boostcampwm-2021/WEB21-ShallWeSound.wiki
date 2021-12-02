
## ERD & API
![](https://i.imgur.com/MqEBSRm.png)
![](https://i.imgur.com/MQgKvPm.png)


**GET /api/music/{MID}**
- 음악 재생에 필요한 API
- MID를 이용해 음악 정보 호출

```json=
//response
{
    path : 음악이 서버에 저장된 경로 (path)
}
```



**GET /api/musics/{name}**
- 음악 검색결과에 필요한 API
```json=
//resopnse
{
    MID : 음악 id (MID),
    name : 곡명
    thumbnail : 서버 썸네일 저장 경로,
    singer : 가수,
    description : 곡 설명,
    path : 서버 음악 저장 경로
}
```

**GET /api/rooms/{name}**
- 방 검색결과에 필요한 API
```json=
//reponse
{
    RID : 소켓 room id,
    name : 방 이름,
    description : 방 설명,
    count : 방 현재 인원 수
}
```


**POST /upload**
- 음악 업로드에 필요한 API
```json=
//body
{
    singer : 가수,
    description : 곡 설명,
    thumbnail : 사진 파일,
    music : 음악 파일,
}
//response
status 200
```

**GET /api/rooms/userList/{roomTitle}**
- 유저리스트 출력에 필요한 API
```json=
//reponse
{
   userList : 방에 접속해있는 유저 리스트,
}
```
**GET /download**
- 노래 재생에 필요한 API
```json=
//reponse
{
   sigendURL : 오브젝트 스토리지에 있는 데이터에 접근할 수 있는 URL, 
}
```

**GET /oauth/kakao**
- KAKAO 인증에 필요한 API
```json=
//reponse
{
   userID : userID를 저장한 Cookie,
   userEmail : userEmail을 저장한 Cookie,
   jwt : jwt를 저장한 Cookie,
}
```
**GET /oauth/github**
- GITHUB 인증에 필요한 API
```json=
//reponse
{
   userID : userID를 저장한 Cookie,
   userEmail : userEmail을 저장한 Cookie,
   jwt : jwt를 저장한 Cookie,
}
```


