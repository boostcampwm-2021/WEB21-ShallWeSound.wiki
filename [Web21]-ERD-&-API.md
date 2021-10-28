
## ERD & API
![](https://i.imgur.com/MqEBSRm.png)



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



**POST /api/music**
- 음악 업로드에 필요한 API
```json=
//body
{
    name : 음악이름,
    singer : 가수,
    description : 곡 설명,
    thumbnail : 사진 파일,
    music : 음악 파일,
}
//response
status 200
```
