 🎓 학습 내용 정리: 
- [[Spring] 예외 처리와 오류 페이지](https://velog.io/@bienlee/Spring-%EC%98%88%EC%99%B8-%EC%B2%98%EB%A6%AC%EC%99%80-%EC%98%A4%EB%A5%98-%ED%8E%98%EC%9D%B4%EC%A7%80)
- [[Spring] API 예외 처리](https://velog.io/@bienlee/Spring-API-%EC%98%88%EC%99%B8-%EC%B2%98%EB%A6%AC)

## 🌐 **에러 페이지(Error Page)**
웹 사이트에서 발생할 수 있는 다양한 예외 상황에 대비하여 에러 페이지를 구현하고, 사용자에게 적절한 에러 메시지를 표시합니다.

# 👪 사용자 페이지
사용자 발생 예외를 통해 발생 가능한 예외 상황에 대응 했습니다. 
- ```ErrorCode.class```: 발생 가능한 에러를 정리하는 Enum 클래스 입니다.
- ```ErrorDTO```: 프론트엔드에 Error와 관련된 정보를 전달하기 위한 DTO 입니다.
- ```GlobalExceptionHandler```: 컨트롤러에서 발생하는 에러들을 처리합니다. 

### 🖼️ 구현 화면
|로그인 오류|페이지 접근 오류|
|---|---|
|![image](https://github.com/gumgu/Spring-Vue-Board/assets/87007010/c3550368-29a7-40c9-b4d3-e2ce531848b5)|![image](https://github.com/gumgu/Spring-Vue-Board/assets/87007010/0c5b78a6-0af4-4dee-87d3-86414679f3bd)|

#### 🔗 ErrorDTO (에러 DTO)
- 프론트엔드에 에러와 관련된 정보를 전달하기 위한 DTO입니다.
- ErrorCode를 기반으로 ErrorDTO를 생성합니다.

<details>

<summary>ErrorDTO</summary>

```
package com.study.global.error.dto;

import lombok.Data;

/**
 * 에러(Exception) 정보를 표현하는 DTO입니다.
 */
@Data
public class ErrorDTO {

    private int status; // 에러 코드
    private String message; // 에러 정보

    public ErrorDTO() {}

    /**
     * ErrorCode를 이용하여 ErrorDTO를 생성하는 생성자
     *
     * @param errorCode 에러 코드와 메시지를 가진 ErrorCode 객체
     */
    public ErrorDTO(ErrorCode errorCode) {
        this.status = errorCode.getStatus();
        this.message = errorCode.getMessage();
    }
}
```
</details>


#### 🔗 ErrorCode (에러코드)
- 발생 가능한 에러를 정리하는 Enum 클래스입니다.
- 각 에러 코드에는 해당 상황에 대한 고유한 코드와 에러 메시지가 정의되어 있습니다.


<details>
<summary>ErrorCode</summary>

```
package com.study.global.error.dto;

import lombok.AllArgsConstructor;
import lombok.Getter;

/**
 * 발생 가능한 에러를 정리하는 Enum 입니다.
 */
@Getter
@AllArgsConstructor
public enum ErrorCode {

    INVALID_TOKEN(401,"token invalid"),
    DUPLICATE_USERNAME(402, "중복된 아이디 입니다."),
    EXPIRED_ACCESS_TOKEN(403, "Access Token이 만료되었습니다."),
    NO_SUCH_BOARD_ID(404, "존재하지 않는 게시글 ID 입니다."),
    LOGIN_FAILED(405, "아이디와 비밀번호가 일치하지 않아 로그인에 실패했습니다."),
    EXCEPTION(400, "서버 오류 발생");

    private final int status; // 에러코드
    private final String message; // 에러 메시지

}
```
</details>

#### 🔗 Error Page (오류 페이지)
- 웹 사이트에서 발생하는 예외 상황에 대응하여 구현된 페이지입니다.
- 사용자에게 상황별 에러 메시지를 표시하고, 메인 페이지로 이동할 수 있는 링크를 제공합니다.

<details>

<summary>ErrorPage</summary>

```
<template>
  <div class="error-page">
    <div class="error-content">
      <h1>오류 페이지</h1>
      <p>{{ errorMessage }}</p>
      <router-link to="/">메인 페이지로</router-link>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ErrorPage',
  data() {
    return {
      errorMessage: this.$route.params.errorMessage || "존재하지 않는 게시글입니다."
    };
  },
  created() {
    console.log('errorMessage', this.$route.params.errorMessage)
  }
};
</script>
```

</details>

#### 🔗 GlobalExceptionHandler (API 예외 처리 클래스)
- 실제 컨트롤러에서 발생 가능한 예외를 처리하는 Global Exception Handler 입니다.

<details>
<summary>GlobalExceptionHandler</summary>

```
package com.study.global.error.handler;

import com.study.global.api.dto.APIResult;
import com.study.global.api.dto.State;
import com.study.global.error.dto.ErrorCode;
import com.study.global.error.dto.ErrorDTO;
import com.study.global.error.exception.InvalidTokenException;
import com.study.global.error.exception.LoginFailedException;
import com.study.global.error.exception.NoSuchBoardSeqException;
import io.jsonwebtoken.ExpiredJwtException;
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.HttpStatus;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestControllerAdvice;

/**
 * Exception을 다루기 위한 클래스 입니다.
 * - Exception 발생 시,
 * - APIResult. state : FAILURE(0)
 * - APIResult. result : ErrorDTO(ErrorCode, message)
 */
@Slf4j
@RestControllerAdvice
public class GlobalExceptionHandler {

    /**
     * 잘못된 게시글 ID로 접근하는 경우, 에러 문자를 반환합니다.
     *
     * @param ex(NoSuchBoardIdException)
     * @return ErrorDTO
     */
    @ExceptionHandler(NoSuchBoardSeqException.class)
    public ResponseEntity<APIResult> handleNoSuchBoardIdException(NoSuchBoardSeqException ex) {
        log.info("handleNoSuchBoardIdException 적용");

        ErrorDTO errorDTO = new ErrorDTO(ErrorCode.NO_SUCH_BOARD_ID);

        APIResult apiResult = new APIResult();
        apiResult.setState(State.FAILURE);
        apiResult.putResult("errorDTO", errorDTO);
        return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(apiResult);
    }

    /**
     * 아이디, 비밀번호가 일치하지 않는경우, 로그인 오류 문자를 반환합니다.
     */
    @ExceptionHandler(LoginFailedException.class)
    public ResponseEntity<APIResult> handleLoginFailedException(LoginFailedException ex) {
        log.debug("LoginFailedException 적용");

        ErrorDTO errorDTO = new ErrorDTO(ErrorCode.LOGIN_FAILED);

        APIResult apiResult = new APIResult();
        apiResult.setState(State.FAILURE);
        apiResult.putResult("errorDTO", errorDTO);
        return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(apiResult);
    }

    /**
     * refresh 토큰 갱신 중 발생할 수 있는 InvalidTokenException,
     * ExpiredJwtException 예외를 다룹니다.
     *
     * @param ex InvalidTokenException
     * @return ErrorDTO
     */
    @ExceptionHandler({InvalidTokenException.class, ExpiredJwtException.class})
    public ResponseEntity handleInvalidTokenException(InvalidTokenException ex) {
        log.info("handleInvalidTokenException 적용");

        ErrorDTO errorDTO = new ErrorDTO(ErrorCode.INVALID_TOKEN);

        APIResult apiResult = new APIResult();
        apiResult.setState(State.FAILURE);
        apiResult.putResult("errorDTO", errorDTO);
        return ResponseEntity.status(HttpStatus.UNAUTHORIZED).body(apiResult);
    }

    /**
     * 예상되는 exception 외, 발생할 수 있는 Exception을 대비합니다.
     * @param ex(Exception)
     * @return ErrorDTO
     */
    @ExceptionHandler(Exception.class)
    public ResponseEntity<APIResult> handleAllException(Exception ex) {
        log.info("handleAllException 적용");

        ErrorDTO errorDTO = new ErrorDTO(ErrorCode.EXCEPTION);

        APIResult apiResult = new APIResult();
        apiResult.setState(State.FAILURE);
        apiResult.putResult("errorDTO", errorDTO);
        return ResponseEntity.status(HttpStatus.BAD_REQUEST).body(apiResult);
    }

}
```
</details>

