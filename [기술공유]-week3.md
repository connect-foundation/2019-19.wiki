### Third party Oauth Login (Google)

- 구글 Oauth 인증을 통해 사용자의 회원가입/로그인 기능 구현
- 구글 API에서 제공하는 사용자의 고유한 `id`값과 `display name`을 활용해 회원가입 혹은 로그인 진행

- ###### 구현한 구글 Oauth 로그인 방식
![](https://i.imgur.com/ftFPlrx.png)



###### Passport에서 콜백을 통한 회원가입 처리
```javascript
passport.use(
  new GoogleStrategy(
    {
      clientID: process.env.GOOGLE_OAUTH_CLIENT_ID,
      clientSecret: process.env.GOOGLE_OAUTH_SECRET,
      callbackURL: process.env.GOOGLE_OAUTH_CALLBACK_URL,
    },
    function(accessToken, refreshToken, profile, done) {
      User.findOrCreate({
        where: { user_id: profile.id },
        defaults: {
          name: profile.displayName,
        },
      }).then(([user]) => {
        return done(null, user);
      });
    },
  ),
);
```


***기술적으로 공유할 만한 내용***
##### 쿠키 유효 범위 

- 사용자가 요청하는 주소값(사이트 주소)이 달라질 경우(라우트 설정과 다른 유저 요청) 쿠키를 서버에 전송하지 않는다. (쿠키 유효 X)

- 쿠키는 브라우저 간에 공유되지 않는다. ex) Chrome에서 로그인 한 상태가 Firefox에서 유지되지 않는다. (다시 로그인해야함)

##### 토큰 방식의 문제
- stateless한 토큰의 특성 때문에 토큰을 강제로 만료시킬 수 없다.

- 토큰이 공격자에게 탈취되었다고 가정하면, 공격자는 토큰이 만료될 때까지 서버에 요청을 할 수 있다.
- 토큰의 만료 주기에 대한 고민이 필요하다
    - 주기가 너무 짧다면 로그인을 너무 자주 요구하게 된다.
    - 주기가 너무 길다면 토큰이 탈취되었을 때 피해가 커지게 된다.(피해가 오래 가게 된다.)

- 토큰 인증 방식의 단점을 보완하기 위해 보통은 토큰의 타입을 리프레시 토큰과 액세스 토큰으로 나누어 사용하는 방식을 택한다.
    - 엑세스 토큰
        - 만료 주기가 짧은 토큰으로 사용자 권한/인증에 사용된다.
    - 리프레시 토큰
        - 엑세스 토큰을 새로 발급받기 위해 사용하는 토큰으로 보안을 철저하게 관리해야 한다.
        - 리프레시 토큰까지 탈취당하게 되면 답이 없다.


### Logstash를 이용한 mysql과 Elastic search의 Sync


![migration](https://user-images.githubusercontent.com/12872904/69225171-38eef700-0bc1-11ea-8f09-73d5867364f3.png)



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





### 스트리밍 데이터 생성 모듈
***개발하면서 겪었던 어려운 점***
1. fs모듈을 이용한 디렉토리/파일 삭제 관련
    - 파일이 들어있는 디렉토리를 통째로 삭제할 수 없음
    - 디렉토리 안의 내용물을 재귀적으로 모두 삭제한 후, 디렉토리 삭제하여야 함

2. nCloud VOD Transcoder API 요청을 위한 Signature
    - 암호화 모듈을 이용해서 특정 정보를 암호화 (JWT처럼)
    - Date.now()를 이용해 만든 timestamp는 숫자이므로 문자열로 변환 필요

3. VOD Transcoder API에 요청한 Job Event Callback
    - callback은 HTTP POST로 전송됨 (jobId/status 전송됨)
    - 따라서 콜백응답을 받을 API Server에서 방화벽 설정 필요.
    - Transcoder API 서버의 IP / callback을 보내는 서버의 IP 2가지를 알아내서 API서버포트에 접근을 허용해야만 했다.
    - 고객센터 문의에서 알려준 211.249.59.14 하나만 허용하면 방화벽에 막혔다.
    - 서버 로그에서 체크했을 땐, 49.236.143.202 에서 응답이 왔기 때문..
    - 그렇다고 후자만 허용해도 응답이 막혔다. 해결책은 찾았으나 원인을 모르겠음!

***기술적으로 공유할 만한 내용***
1. 재귀를 이용하여, 비어 있지 않은 디렉토리 삭제하기 ([출처](http://m.blog.daum.net/tstory/453?tp_nil_a=2))
```javascript=
const deleteFolderRecursive = function(path) {
  if (fs.existsSync(path)) {               
    fs.readdirSync(path).forEach(function(file, index){   
      const curPath = `${path}/${file}`;
      if (fs.lstatSync(curPath).isDirectory()) { 
        deleteFolderRecursive(curPath); 
      } else {                                   
        fs.unlinkSync(curPath);
      }
    });
    fs.rmdirSync(path);
  }
};
```

2. VOD Transcoder API에 요청을 보내기 위한 Signature 생성하기 ([참고](https://docs.ncloud.com/ko/apigw/apigw-2-5.html))
```javascript=
// nCloud의 API 서비스를 이용하기 위해 필수적인 시그네처
// method chaining
const crypto = require('crypto');

const Signature = {
  create: (secretKey, method, url, timestamp, accessKey) => {
    const space = " ";
    const newLine = "\n";
  
    const hmac = crypto.createHmac('sha256', secretKey); // 암호화 객체 생성, sha256 알고리즘 선택
    hmac.update(method)		// HTTP 메소드
      .update(space)		// 공백
      .update(url)			// 도메인을 제외한 "/" 아래 전체 url (쿼리스트링 포함)
      .update(newLine)		// 줄바꿈
      .update(timestamp)		// 현재 타임스탬프 (epoch, millisecond)
      .update(newLine)		// 줄바꿈
      .update(accessKey)		// access key (from portal or iam)
      .end();
  
    const hash = hmac.read();
    const encoded_hash = new Buffer.from(hash).toString('base64');
    return encoded_hash;
  },
}

module.exports = Signature;
```

### 우리 팀은 이렇게 협업했어요
- 프론트엔드 측면 페어 프로그래밍
    - 무한 카로셀

- 깃헙 관련 궁금증에 대해 서로 질문하고 합의
    - 공동 팀 작업을 하면서 깃헙 사용에 대해 함께 이야기
    - 전략을 같이 합의

- (저번주에 이어서) 개인의 여가시간을 존중하는 팀 문화
    - 7시에 칼퇴근합니다
    - 야근하지 않습니다
    - 대신 코어타임에 최대한 많이 물어보고, 공부하려 했습니다

