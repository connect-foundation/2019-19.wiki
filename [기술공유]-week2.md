### Webpack, Babel

#### create-react-app vs 직접 webpack, babel 설정
- CRA(create-react-app)
    - Webpack, babel 등 기본 설정이 모두 되어있는 boilder plate.
    - 빠르게 리액트 프로젝트를 시작하고 개발할 수 있으며 문서화가 잘 되어있다는 장점이 있다.
    
- Webpack, Babel을 직접 설정하여 프로젝트 진행
    - React 및 CRA의 내부 동작 방식을 이해하고 학습하는데 효과적이고 의미가 있다고 볼 수 있다.
    - 간단한 프로젝트는 CRA로도 충분히 커버가 가능하지만 프로젝트의 규모가 커지고 복잡해지면 CRA만으로는 프로젝트를 진행하는데 한계가 있을 수 있다.
    - 기본적으로 CRA가 제공해주는 설정 외에 직접 추가적으로 환경을 설정해야 할 상황(ES7 문법 등)이 생기면 webpack, babel 등을 직접 설정해줘야 할 필요가 있다.
    - 학습 목적, 불가피한 상황(직접 추가적으로 webpack, babel 설정을 해야하는 상황) 외에는 CRA를 적극적으로 사용해도 좋다.

### Elastic Search


### elastic search data sync 방법에 대해 

#### 실시간으로 데이터 싱크하기 ( sync )
    - 건바이건으로 엘라스틱서치 데이터를 갱신함
#### 배치로 데이터 싱크하기 ( async )
    - Bulk API로 한 번의 API 호출로 여러 문서를 업데이트할 수 있게 해준다.


![migration](https://user-images.githubusercontent.com/12872904/69225171-38eef700-0bc1-11ea-8f09-73d5867364f3.png)




[출처 URL](https://geniedev.tistory.com/6)
![](https://i.imgur.com/lrtxnaP.png)


[출처 URL](https://americanopeople.tistory.com/274)



mysql => logstash => elastic search 구조로 migration
1. elasticsearch.yml => elasticsearch cluster, node값 설정
2. logstash.yml => path.data 수정
3. logstash-mysql.conf => filter를 사용해서 input => mysql data => output (json file) 구조로 출력


```conf
input {
        jdbc {
                jdbc_connection_string => "jdbc:mysql://localhost:3306/db_name?useTimezone=true&useLegacyDatetimeCode=false&serverTimezone=UTC"
                jdbc_user => "id"
                jdbc_password => "password"
                jdbc_driver_library => ""
                jdbc_driver_class => ""
                statement => "SELECT * FROM videos"
        }
}
output {
        stdout { codec => json_lines }
        elasticsearch {
                hosts => "localhost:9200"
                index => "netflix-db-server"
                document_type => "data"
        }
        file {
                path => "/usr/share/logstash/bin/out.json"
        }
}


```

4. object_storage.js => logstash로 bulk 값으로 받아온 json을 object storage에 연동작업
```javascript

AWS.config.update({
    accessKeyId: process.env.access_key,
    secretAccessKey: process.env.secret_key
});

const S3 = new AWS.S3({
    endpoint,
    region
});



(async () => {

    let object_name = 'sample-folder/';
    // create folder
    await S3.putObject({
        Bucket: bucket_name,
        Key: object_name
    },function(err, data){
        if(err) console.log("err :  ",err, err.stack);
        else console.log("success :  ",data);
    }).promise();

    object_name = 'movie_select.json';

    // upload file
    await S3.putObject({
        Bucket: bucket_name,
        Key: object_name,
        ACL: 'public-read',
        // ACL을 지우면 전체공개가 되지 않습니다.
        Body: fs.createReadStream(local_file_path)
    }).promise();

})(); 

```
5. logstash_init.sh => 쉘스크립트를 사용하여 자동 수행하도록 구현함. 

```bash
#!/bin/bash

cd /usr/share/logstash/bin
./logstash -f logstash-mysql.conf --path.data /usr/share/logstash/data/1
node object_storage.js
```

6. crontab 등록 


```
* * * * * /usr/share/logstash/bin/init_logstash.sh
```




### Streaming 
***개발하면서 겪었던 어려운 점***
1. 스트리밍 영상 요청
    - Transport Stream(ts)파일을 요청하는 게 아님
    - 메타데이터(m3u8)파일을 요청. m3u8 안의 재생목록에 따라 순차적으로 ts파일들을 요청한다.

2. 스트리밍 플레이어의 문제
    - video 태그를 사용한다고 해서 재생할 수 있는 게 아님
    - 크롬, 파이어폭스 등의 브라우저는 hls를 지원하지 않음 ([테스트](http://html5test.com/))
    - hls.js와 같이 재생을 도와주는 라이브러리를 사용해야 함

3. 스트리밍 자동 재생 불가능
    - 브라우저들이 의도치 않은 데이터 전송을 막아놓음
    - 특정 이벤트의 의해 비디오 태그의 play() 메소드를 실행시켜야 함

***기술적으로 공유할 만한 내용***
1. 비동기 작업의 병렬 처리
    - reduce, map, forEach 등을 통해서 Promise들이 담긴 배열을 만든다.
    - Promise.all()이나 for await (... of)를 통해서 다수의 비동기 작업을 병렬 처리할 수 있다.
    - 모두 완료된 후 다음 단계로 넘어감을 보장할 수 있다.
        ```javascript
        // Transcoder API에 다수의 Job 생성 요청 보내는 함수
        requestJobs: async (files) => {
            // requestJob 작업의 Promise 배열 만들기
            const requests = files.map((fileName) => {
            return Transcoder.requestJob(fileName);
            });

            // requestJob 작업 병렬 처리
            await Promise.all(requests);
        }
        ```

2. fluent-ffmpeg 라이브러리를 이용한 손쉬운 스트림 데이터 생성
    - 스트림 데이터를 생성하는 일은 어렵다.
    - 해당 라이브러리를 통해 손쉽게 생성할 수 있다.
    - 현재는 파일이름이 하드코딩된 상태! 동적으로 입력받도록 구현해야 함
    - [ffmpeg format 정보](https://peche326.tistory.com/58)
    - [라디오 스트림 개발기](https://eine.tistory.com/entry/HLS%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-%EB%9D%BC%EC%9D%B4%EB%B8%8C-%EB%9D%BC%EB%94%94%EC%98%A4-%EB%B0%A9%EC%86%A1-%EC%9B%B9-%EC%95%B1-%EA%B0%9C%EB%B0%9C%EA%B8%B0-4?category=717368)
        ```javascript
        // 비디오 정보
        const videoPath = path.join(__dirname, "../videos/");
        const testPath = path.join(
          videoPath,
          "/슈퍼맨이 돌아왔다 302회 티저 - 월벤져스네.mp4"
        );

        // 스트림 데이터로 분할하는 작업 시작
        ffmpeg(testPath, { timeout: 432000 })
          .addOptions([
            "-profile:v baseline", // baseline profile (level 3.0) for H264 video codec
            "-level 3.0",
            "-hls_time 10", // 10 second segment duration
            "-hls_list_size 0", // Maxmimum number of playlist entries (0 means all entries/infinite)
            "-f hls" // HLS format
          ])
          .output(videoPath + "test.m3u8")
          .on("end", function() {
            console.log("성공!")
          })
          .on("error", function(err) {
            console.error("Error while ffmpeg processing:", err);
          })
          .run();
        ```

### 우리 팀은 이렇게 협업했어요
- 프론트엔드 방면에서 페어 프로그래밍
    - Webpack/Babel + eslint/prettier 수정
    - 메인 썸네일 구현

- 아키텍쳐 그림을 통한 공동 학습
    - 헷갈리는 서버 구조를 구조도를 그려가며 함께 이해
    - 산출물은 위키에 별도 기록

- 개인의 여가시간을 존중하는 팀 문화
    - 7시에 칼퇴근합니다
    - 야근하지 않습니다
    - 대신 코어타임에 최대한 많이 물어보고, 공부하려 했습니다