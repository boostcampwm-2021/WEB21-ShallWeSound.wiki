# Shell We Sound

## 0. 기획 의도
사운드 클라우드처럼 사용자가 올린 음악을 공유할수 있는 플랫폼입니다.
단순히 공유를 넘어서, 특정 사용자가 재생하고 있는 음악을 실시간으로 같이 들으며 소통할 수 있는 기능을 추가했습니다.

## 1. 주요 기능

- 사용자가 직접 음악을 업로드할 수 있습니다.
- 원하는 음악을 검색하여 재생 가능합니다.
- 공유 스트리밍 기능을 제공합니다.
    - 방을 검색하여 원하는 방에 입장 가능합니다.
    - 이 기능을 통해 다수의 사용자가 하나의 노래를 동시에 같이 청취할 수 있습니다. 
    - 채팅을 통한 의사소통도 가능합니다.


## 2. C4 diagram

**1. context**

![](https://i.imgur.com/8RwDPi1.png)
<br/>

**2. container**

![](https://i.imgur.com/Gm0FcvP.png)
<br/>

**3. component**

- app component

![](https://i.imgur.com/ShKhHvb.png)
<br/>

- main page component

![](https://i.imgur.com/muexFn4.png)
<br/>

- result page (search result page) component

![](https://i.imgur.com/0VLKhYO.png)
<br/>

- music streaming page component

![](https://i.imgur.com/DtvjOZc.png)
<br/>

- music sharing page component

![](https://i.imgur.com/noMWpMb.png)
<br/>

- music upload page component

![](https://i.imgur.com/3StlRcP.png)
<br/>






## 3. MockUp Design

### Main Page ###

![](https://i.imgur.com/joB6VD9.png)

### Result Page ###

![](https://i.imgur.com/kCWj32n.png)

### Share Page ###

![](https://i.imgur.com/E8ge1zX.png)

### Room Page ###

![](https://i.imgur.com/e2aQRVZ.png)

### Upload Page ###

![](https://i.imgur.com/CjJ9YYn.png)


### Stream Page ###

![](https://i.imgur.com/SJyY9rI.png)

## 4. ERD & API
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


## 참고자료
- C4 관련 자료: https://engineering.linecorp.com/ko/blog/diagramming-c4-model-c4-plantuml/#DiagrammingsoftwarearchitectureusingC4modelandC4PlantUML_ko-C4%EB%AA%A8%EB%8D%B8
