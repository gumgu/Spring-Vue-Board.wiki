 🎓 학습 내용 정리: 
- [Vue.js란?](https://velog.io/@bienlee/Vue-Vue.js-%EC%9E%85%EB%AC%B8)
- [[vue] #6. 컴포넌트 통신](https://velog.io/@bienlee/vue-6.-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8-%ED%86%B5%EC%8B%A0)
- 

## 🌐 기능 요약
- **공지사항(Notice Board)**: 웹 사이트 관련 공지사항을 제공합니다.
- **자유게시판(Free Board)** : 사용자들끼리 소통하고 정보를 공유할 수 있는 공간을 제공합니다.
- **갤러리 게시판(Gallery Board)**: 다양한 이미지와 미디어를 공유하고 업로드할 수 있는 기능을 제공합니다.
- **문의게시판(Q&A)** : 사용자의 문의사항을 관리하고 답변합니다.

# 👪 사용자 페이지
Restful API를 통해 Spring-Vue SPA 방식을 구현했습니다.
Vue.js로 화면을 컴포넌트화하여 보다 구조적이고 관리하기 쉽도록 제작했습니다.


## 🔗 NoticeBoard(공지사항)
- 요약: 웹 사이트와 관련된 공지사항을 효과적으로 전달합니다.
- 주요 기능:
   - 공지사항을 조회 가능합니다.
   - 관리자가 '알림글'로 표시한 게시글 중 최근 5개의 게시글이 상위에 우선 표시되며, 화면 표현에 구분을 둡니다.

```
    @GetMapping("/notices") : 리스트를 출력합니다.
    @GetMapping("/notice/{seq}") : 개별 게시글을 조회합니다.
```


### 🖼️ 구현 화면
|공지사항 리스트|공지사항 조회|
|---|---|
|![](https://velog.velcdn.com/images/bienlee/post/2988f41f-de5d-471a-9eb3-03129d153cc6/image.png)|![image](https://github.com/gumgu/Spring-Vue-Board/assets/87007010/2eff770a-3574-4d3c-8273-53464c50ccc6)|

### 🖥️ 코드

<details>
<summary>NoticeController</summary>

```
@Slf4j
@RestController
@RequiredArgsConstructor
@CrossOrigin(origins = "http://localhost:3030")
@RequestMapping("/api/board")
public class NoticeBoardController {

    /**
     * 공지사항(Notice) 게시글 서비스
     */
    private final NoticeBoardService noticeBoardService;

    /**
     * 주어진 검색 조건에 맞춰 공지사항 리스트를 조회합니다.
     *
     * @param boardSearch 검색조건
     * @return 공지사항 리스트
     */
    @GetMapping("/notices")
    public APIResult getNotices(@ModelAttribute("boardSearchCondition") BoardSearchCondition boardSearch) {

        log.info("NoticeController boardSearch = {}", boardSearch);

        // 게시판의 종류를 지정합니다.
        boardSearch.setType("N");

        // 게시판의 카테고리를 조회합니다.
        List<Category> categoryList = noticeBoardService.getCategoryList("N");

        // 검색 조건에 맞는 게시글을 조회합니다.
        List<Board> boardList = noticeBoardService.findNoticeBoardList(boardSearch);
        log.info("controller noticeList = {}", boardList);

        // 검색 조건에 맞는 게시글 수를 조회합니다.
        int totalListCount = noticeBoardService.findNoticeBoardListCount(boardSearch);
        boardSearch.setTotalListCount(totalListCount);

        // 알림글을 가져옵니다.
        List<Board> alertList = noticeBoardService.findAlertList(5);

        APIResult apiResult = new APIResult();
        apiResult.setState(State.SUCCESS);
        apiResult.putResult("categoryList", categoryList);
        apiResult.putResult("boardList", boardList);
        apiResult.putResult("alertList", alertList);
        apiResult.putResult("totalListCount", totalListCount);
        return apiResult;
    }

    /**
     * 주어진 seq와 일치하는 공지사항을 조회합니다.
     *
     * @param seq
     * @return
     */
    @GetMapping("/notice/{seq}")
    public APIResult getNotice(@PathVariable int seq) {

        Board board = noticeBoardService.findNoticeBySeq(seq);

        // 조회수 증가.
        noticeBoardService.updateReadCount(seq);

        APIResult apiResult = new APIResult();
        apiResult.putResult("board", board);
        return apiResult;
    }

    /**
     * 메인 페이지에 출력될 최신 공지사항을 조회합니다.
     *
     * @param count 공지사항 리스트 사이즈
     * @return 공지사항 리스트
     */
    @GetMapping("/notices/{count}")
    public APIResult getMainNotices(@PathVariable Integer count) {
        log.info("count = {}", count);

        BoardSearchCondition boardSearch = new BoardSearchCondition();

        // 게시판의 종류를 지정합니다.
        boardSearch.setType("N");
        boardSearch.setPageSize(count);

        // 검색 조건에 맞는 게시글 리스트를 조회합니다.
        List<Board> boardList = noticeBoardService.findNoticeBoardList(boardSearch);
        log.info("controller noticeList = {}", boardList);

        // 알림글을 가져옵니다.
        List<Board> alertList = noticeBoardService.findAlertList(1);

        APIResult apiResult = new APIResult();
        apiResult.setState(State.SUCCESS);
        apiResult.putResult("boardList", boardList);
        apiResult.putResult("alertList", alertList);
        return apiResult;
    }
}
```
</details>


<details>
  
<summary>NoticeBoardList.vue</summary>

```
  <template>
  <div class="container mt-4">
    <div class="row">
      <div class="col-md-12 text-start">
        <h1>공지사항</h1>
      </div>
    </div>

    <div>
      <SearchBar :categoryList="categoryList"
                 :totalListCount="totalListCount"
                 :parentCurrentPage="this.boardSearchCondition.currentPage"
                 @search="loadBoardList"/>
      <ListTable :boardList="boardList"
                 :alertList="alertList"
                 @showDetail="moveToDetail"/>
      <BoardPagination :totalListCount="totalListCount"
                  :pageSize="this.boardSearchCondition.pageSize"
                  @pageChange="changePage"/>
    </div>
  </div>
</template>

<script>
import {getNoticeBoardList} from "@/api/BoardAxios";
import ListTable from "@/components/board/ListTable.vue";
import SearchBar from "@/components/board/SearchBar.vue";
import BoardPagination from "@/components/board/BoardPagination.vue";

export default {
  name:'NoticeBoardList',
  components: {
    BoardPagination,
    SearchBar,
    ListTable,
  },
  data() {
    return {
      totalListCount: undefined, // 서버에서 받아오는 총 게시물 수
      boardList: [], // 게시글 리스트
      alertList: [], // 알림글 리스트
      categoryList: [], // 카테고리명 리스트

      boardSearchCondition: {
        // 검색, 정렬 변수
        type: undefined,
        fromData: undefined,
        toDate: undefined,
        search: undefined,
        categoryId: '',
        orderStandard: 'date',
        orderSequence: 0,
        // qna 변수
        myQnaOnly: undefined,

        // 페이징 변수
        currentPage: 1,
        pageSize: 30,
        totalListCount: undefined
      }
    };
  },
  created() {
    this.loadBoardList()
  },
  methods: {
    async loadBoardList(boardSearchCondition) {

      // null이 아닌경우 검색 조건을 적용합니다.
      if (boardSearchCondition != undefined) {
        this.boardSearchCondition = boardSearchCondition;
        console.log("updated boardSearchCondition", this.boardSearchCondition)
      }

      // 검색 요청 및 결과를 업데이트 합니다.
      await getNoticeBoardList(this.boardSearchCondition)
          .then(({boardList, alertList, categoryList, totalListCount}) => {
                this.boardList = boardList;
                this.alertList = alertList;
                this.categoryList = categoryList;
                this.totalListCount = totalListCount;
              }
          )
    },
    changePage(newPage) {
      // 페이지 변화를 적용합니다.
      this.boardSearchCondition.currentPage = newPage;
      this.loadBoardList(this.boardSearchCondition)
    },
    moveToDetail(seq) {
      this.$router.push({
        name: 'NoticeBoardDetail',
        params: { seq: seq },
      })
    }
  }
};
</script>
```
</details>


## 🔗 FreeBoard(자유게시판)
- 요약: 사용자가 자유롭게 게시글을 작성하고, 첨부파일(사진, zip)을 등록할 수 있습니다.
- 주요기능:
   - 제한된 타입의(이미지 파일, 압축파일) 파일을 5개까지 업로드 하도록 검증합니다.
   - 파일 다운로드가 가능합니다.
   - 댓글 조회, 작성 및 삭제가 가능합니다.
```
    @PostMapping("/free")
    @GetMapping("/free/{seq}")
    @PostMapping("/free/{seq}")
    @GetMapping("/frees/{count}")
    @DeleteMapping("/free/{seq}")
```
### 🖼️ 구현 화면
|자유게시판 리스트| 자유게시글 조회|
|---|---|
|![image](https://github.com/gumgu/Spring-Vue-Board/assets/87007010/30eee1bc-780f-43ca-a35c-1b0419cde8d9)|![image](https://github.com/gumgu/Spring-Vue-Board/assets/87007010/af67b434-70b9-44bf-89a8-f6cf065eabfd)|
|자유게시글 작성||
|![image](https://github.com/gumgu/Spring-Vue-Board/assets/87007010/57ec59a1-3bd8-4078-a6d8-c98460d43024)||

### 🖥️ 코드
<details>

<summary>FreeBoardService</summary>

```
    /**
     * 새로운 자유 게시글을 등록합니다.
     *
     * @param freeBoardDTO 등록할 게시글 정보
     * @return 등록된 게시글 정보 (boardId 포함)
     * @throws IOException
     */
    public FreeBoardDTO saveFreeBoard(FreeBoardDTO freeBoardDTO) throws IOException {

        boardRepository.saveBoard(freeBoardDTO);

        if (!ParamUtil.isNull(freeBoardDTO.getAddFiles())) {
            // 첨부한 파일이 있는 경우, 서버에 업로드하고 db에 해당 정보를 저장합니다.
            for (MultipartFile file : freeBoardDTO.getAddFiles()) {
                log.info("saveFreeBoar의 file = {}", file);
                FileDTO fileDTO = fileUtil.uploadFile(file);
                log.info("fileDTO = {}", fileDTO);
                fileRepository.saveFile(fileDTO, freeBoardDTO.getSeq());
            }
        }
        return freeBoardDTO;
    }
```

</details>


<details>


<summary>FreeBoardWrite.vue</summary>


```
<template>
  <head>
    <!-- Bootstrap CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.1.3/dist/css/bootstrap.min.css" rel="stylesheet"
          integrity="sha384-1BmE4kWBq78iYhFldvKuhfTAU6auU8tT94WrHftjDbrCEXSU1oBoqyl2QvZ6jIW3" crossorigin="anonymous">
  </head>
  <div class="container mt-4">
    <div class="row">
      <div class="col-md-12 text-start">
        <h1>자유게시판</h1>
      </div>
    </div>
    <div class="row mt-4">
      <div class="col-md-12">
        <form @submit.prevent="registerFreeBoard">
          <table class="table">
            <tr>
              <th><label for="category" class="form-label">분류</label></th>
              <td>
                <select id="category" class="form-select" v-model="freeBoardDTO.categoryId">
                  <option value="hobby">취미</option>
                  <option value="humor">유머</option>
                  <option value="touching">감동</option>
                </select>
              </td>
            </tr>
            <tr>
              <th><label for="title" class="form-label">제목</label></th>
              <td><input type="text" id="title" class="form-control" placeholder="제목을 입력하세요"
                         v-model="freeBoardDTO.subject">
              </td>
            </tr>
            <tr>
              <th><label for="content" class="form-label">내용</label></th>
              <td><textarea id="content" class="form-control" rows="5" placeholder="내용을 입력하세요"
                            v-model="freeBoardDTO.content"></textarea></td>
            </tr>
            <tr>
              <th><label for="attachment" class="form-label">첨부</label></th>
              <td>
                <p>
                  jpg, gif, png, zip 파일만 파일사이즈 2MB 까지 업로드 가능합니다.
                </p>

                <div v-if="freeBoardDTO.files" v-for="file in freeBoardDTO.files">
                  <span @click="downloadFile(file)">🗎 {{ file.originName }}</span>
                  <button type="button" class="btn btn-dark" @click="deleteFile(file.fileName)">삭제</button>
                </div>

                <div class="attachInput" v-for="uploadRow in uploadRows">
                  <input type="file" ref="attach" @change="handleFile($event, uploadRow)">
                  <button type="button" class="attachBtn btn btn-outline-dark" @click="removeRow(uploadRow)">x</button>
                </div>
                <button type="button" class="attachBtn btn btn-outline-dark" @click="addRow">Add uploadRow</button>

              </td>
            </tr>
          </table>
          <WriteButtons @register="registerFreeBoard"
                        @cancel="cancel"/>
        </form>
      </div>
    </div>
  </div>
</template>

<script>
import {getFreeBoardDetail, saveFreeBoard, updateFreeBoard} from "@/api/BoardAxios";
import WriteButtons from "@/components/board/WriteButtons.vue";
import {downloadFile} from "@/api/FileAxios";

export default {
  name: 'FreeBoardWrite',
  components: {WriteButtons},
  data() {
    return {
      freeBoardDTO: {
        // board 변수
        seq: undefined,
        subject: undefined,
        content: undefined,
        categoryId: undefined,

        // freeBoardDTO 변수
        files: [],
        deleteFileNames: [],
        addFiles: []
      },

      // 첨부파일 html 추가를 위한 변수
      uploadRows: [
        {
          file: {}
        },
      ],
    }
  },
  /**
   * update를 위한 접근인 경우, seq의 게시글을 불러옵니다.
   * @param seq 불러올 게시글 번호
   * @returns {Promise<void>}
   */
  created() {
    if (this.$route.params.seq !== undefined) {
      this.freeBoardDTO.seq = this.$route.params.seq;
      getFreeBoardDetail(this.freeBoardDTO.seq)
          .then(({board}) => {
            console.log("this.freeBoardDTO:", this.freeBoardDTO);
            this.freeBoardDTO.subject= board.subject;
            this.freeBoardDTO.content= board.content;
            this.freeBoardDTO.categoryId= board.categoryId;
            this.freeBoardDTO.files= board.files;
          });
    }
  },
  methods: {
    downloadFile,
    /**
     * 새로운 첨부파일 업로드 행을 추가합니다.
     * - 5개까지 추가 가능
     */
    addRow() {
      if (this.uploadRows.length + this.freeBoardDTO.files.length < 5) {
        this.uploadRows.push({file: ""})
      } else {
        alert("5개까지 업로드 가능합니다.");
      }
    },

    /**
     * 선택된 첨부파일 업로드 행을 삭제합니다.
     * - 단, 남은 행이 1개가 아닐 때.
     * - input 요소의 파일 선택 내용을 초기화합니다.
     */
    removeRow(uploadRow) {
      const index = this.uploadRows.indexOf(uploadRow);

      // 최소 2개의 행이 남아있을 때,
      if (index !== -1 && this.uploadRows.length !== 1) {

        // input 요소에 있는 파일 선택 내용을 초기화합니다.
        const inputElement = this.$refs.attach[index];
        if (inputElement) {
          inputElement.value = '';
        }

        // input요소를 제거합니다.
        this.uploadRows.splice(index, 1);
      }
    },

    /**
     * 업로드한 파일의 (타입, 크기)를 검증하고 업로드 배열에 추가합니다.
     * - 파일 타입: gif, png, jpeg, zip
     * - 파일 크기: 2MB
     * @param event
     */
    handleFile(event, uploadRow) {
      const selectedFile = event.target.files[0];
      if (selectedFile) {

        // 선택된 파일이 업로드 가능한 확장자인지 확인합니다.
        if (!['image/gif',
          'image/png',
          'image/jpeg',
          'application/x-zip-compressed'].includes(selectedFile.type)) {
          alert("jpg, gif, png, zip 파일만 업로드 가능합니다.");
          event.target.value = '';
        }

        // 선택된 파일이 업로드 가능한 사이즈인지 확인합니다.
        else if (selectedFile.size > 16777216) {
          alert("크기가 2MB보다 작은 파일만 업로드 가능합니다!");
          event.target.value = '';
        }

        else {
          // 검증 성공 시, 해당 행의 file(임시 저장 공간)에 파일을 주가합니다.
          uploadRow.file = selectedFile;
        }
      }
    },

    /**
     * 게시글 작성 & 수정
     * - uploadRow(행)에 임시저장된 파일을 addFile에 추가합니다.
     * - (seq가 undefined인 경우) 새로운 게시글을 작성합니다.
     * - (seq가 값을 가지는 경우) 게시글을 수정합니다.
     */
    registerFreeBoard() {

      // uploadRows에 첨부된 파일을 addFiles에 저장합니다.
      for (let uploadRow of this.uploadRows) {
        // if (Object.keys(uploadRow.file).length !== 0) {
        if (uploadRow.file !== null && uploadRow.file !== '') {
          console.log('uploadRow.file', uploadRow.file);
          this.freeBoardDTO.addFiles.push(uploadRow.file);
        }
      }

      // 새로운 게시글 등록
      if (this.freeBoardDTO.seq === undefined) {
        saveFreeBoard(this.freeBoardDTO)
            .then((seq) => {
              this.$router.push({name: 'FreeBoardDetail', params: {seq: seq}})
            });
      }

      // 게시글 수정
      else {
        updateFreeBoard(this.freeBoardDTO)
            .then(()=> {
              this.$router.push({name: 'FreeBoardDetail', params: {seq:this.freeBoardDTO.seq}})
            })

      }

    },

    /**
     * 취소버튼: 이전 페이지로 돌아갑니다.
     */
    cancel() {
      this.$router.go(-1);
    },

    //============================== Update인 경우
    /**
     * 삭제 요청한 첨부파일명을 deleteFile 배열에 담습니다.
     */
    deleteFile(fileName) {

      // deleteFile 배열에 추가
      this.freeBoardDTO.deleteFileNames.push(fileName);

      // freeBoardDTO.file에서 요청 파일 제거
      for (let i = 0; i < this.freeBoardDTO.files.length; i++) {
        if (this.freeBoardDTO.files[i].fileName === fileName) {
          this.freeBoardDTO.files.splice(i, 1);
        }
      }
    }
  },


}
</script>
```
</details>

## 🔗 GalleryBoard(갤러리 게시판)
- 요약: 사용자가 다양한 이미지파일을 업로드 할 수 있습니다.
- 주요기능:
   - 제한된 타입의(이미지 파일) 파일을 20개까지 업로드 가능합니다.
   - 배너 형식으로 이미지 파일을 넘겨가며 확인 가능합니다.

### 🖼️ 구현 화면
|갤러리 리스트|갤러리 조회|
|---|---|
|![image](https://github.com/gumgu/Spring-Vue-Board/assets/87007010/ce65602a-3307-4645-9f2e-1243e7ad493b)|![image](https://github.com/gumgu/Spring-Vue-Board/assets/87007010/2d64c3ba-3566-4c19-8ce7-180348fb2467)|

