# Photos

> **Firebase와 연동하여 데이터 관리**

> **Redux toolkit, Thunk로 Photos store 관리 & 데이터 사용**

<br>

#### ✔️ 키워드로 사진 검색
#### ✔️ Filter
  - 모든 사진
  - 내가 올린 사진
#### ✔️ Modal창 오픈
  - 사진 업로드/보기/업데이트/삭제
  - 사진 기록/수정 Editor
  - 사진 크게 보기

<br>

### 💻 Code
<details>
 <summary>Photos.tsx</summary>

``` JavaScript
// 사진에 대한 정보 Default object
export const defaultPhotolist = {
  id: "",
  photo: {
    creatorId: "",
    userNickname: "",
    createdAt: "",
    keyword1: "",
    keyword2: "",
    keyword3: "",
    dateTime: 0,
    isEdit: false,
    fileURL: "",
  },
};

const Photos = () => {
  const isLoggedIn = useAppSelector((state) => state.user.isLoggedIn);
  const user = useAppSelector((state) => state.user.uid);
  const data = useAppSelector((state) => state.photos.photoArray);

  const [openEditorModal, setOpenEditorModal] = useState(false);
  const [isNewPost, setIsNewPost] = useState(false);

  const [searchKeyword, setSearchKeyword] = useState("");
  const [photoFilter, setPhotoFilter] = useState("all");

  ...

  // 키워드 검색
  const filterSearchKeyword = (item: PhotoListItems) => {
   let getKeyword =
      item.photo.keyword1.includes(searchKeyword) ||
      item.photo.keyword2.includes(searchKeyword) ||
      item.photo.keyword3.includes(searchKeyword);
   return getKeyword;
  };

  // Filter (모든사진/내가 업로드한 사진)
  const getPhotoFilter = () => {
  const photoByButton =
    photoFilter === "all"
      ? data
      : data.filter((item) => item.photo.creatorId === user);

  const getPhotos =
    searchKeyword === ""
      ? photoByButton
      : photoByButton.filter((item) => filterSearchKeyword(item));

    return getPhotos;
  };

return (
    <Card>
      <PhotoHeader openEditorModal={openEditorModal}>
        <h3>나의 베스트컷을 기록하고, 공유해 보세요 📸</h3>
        <Input
          type="text"
          onChange={(e) => setSearchKeyword(e.target.value)}
          placeholder="키워드로 검색하세요 :)"
	  ...
        />
        <ButtonBox isModal={openEditorModal}>
          <Button
            type="button"
            value="all"
            onClick={(e: React.MouseEvent<HTMLButtonElement>) =>
              setPhotoFilter((e.target as HTMLButtonElement).value)
            }
           ...
          >
            All
          </Button>
          <Button
            type="button"
            value="best-shot"
            onClick={(e: React.MouseEvent<HTMLButtonElement>) =>
              setPhotoFilter((e.target as HTMLButtonElement).value)
            }
           ...
          >
            나의 베스트 컷📸
          </Button>
          <Button
            type="button"
            value="write"
            onClick={showModalHandler}
           ...
          >
            기록하고 공유하기🖍
          </Button>
        </ButtonBox>
        // 사진 업로드 Editor 모달창 열기 (새 글/수정)
        {openEditorModal && (
          <PhotoEditorModal
            targetPhoto={defaultPhotolist}
            setOpenEditorModal={setOpenEditorModal}
            setIsNewPost={setIsNewPost}
          />
        )}
      </PhotoHeader>
      {data.length !== 0 ? (
        <PhotoList data={getPhotoFilter()} isNewPost={isNewPost} />
      ) : (
	// 사진 데이터가 없을 때
        <NoPhotoMessage>
          <h4>아직 공유된 사진이 없습니다 :(</h4>
          <FcStackOfPhotos size="100" />
        </NoPhotoMessage>
      )}
    </Card>
  );
};
```
</details>

<br>

### 🖥 View
<details>
 <summary>Photos page</summary>
 <img width="847" alt="Photos page" src="https://github.com/itsyuna/Foot-Salon/assets/78221818/0ba4c475-23fe-48c6-8c50-180e6ba78b48">  
</details>

<details>
 <summary>사진 업로드</summary>
 <img width="865" alt="Upload photo" src="https://github.com/itsyuna/Foot-Salon/assets/78221818/a14241ca-581f-4ba7-916f-3279eca760e1">
</details>

<details>
 <summary>사진 수정하기</summary>
 <img width="700" alt="Edit photo" src="https://github.com/itsyuna/Foot-Salon/assets/78221818/36ce3f30-4782-4745-b20b-2c3d1f4c362c">
</details>

<details>
 <summary>사진 크게보기</summary>
 <img width="800" alt="View photo" src="https://github.com/itsyuna/Foot-Salon/assets/78221818/16243a3f-6c09-4c02-89aa-dcca227b3ce1">
</details>

<details>
 <summary>키워드 찾기</summary>
 <img width="866" alt="Search keyword" src="https://github.com/itsyuna/Foot-Salon/assets/78221818/e076b40c-c8ff-4c07-aea1-3df5115d7e75">
</details>

<details>
 <summary>사진 Posting이 없을 시</summary>  
 <img width="768" alt="사진 Posting이 없을 시" src="https://github.com/itsyuna/Foot-Salon/assets/78221818/a79168c3-9fee-4842-97eb-ecfc4b2adf40">
</details>