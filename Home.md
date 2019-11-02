
# **Base URL**
localhost:3000/
***



# Users
회원가입

로그인

# Category

## 1. [GET]전체 카테고리 조회(/categories/)


@Header("Content-Type") content_type:String


SUCCESS

`{

    "success": true,
    "message": "목록 조회 성공",
    "data": [
        {
            "category": "joker",
            "voteNum": 100
        },
        {
            "category": "horror",
            "voteNum": 70
        },
        {
            "category": "shrek",
            "voteNum": 30
        }
    ]
}`

## 2. [GET]특정 카테고리 조회(/categories/{category})



@Header("Content-Type") content_type:String,

@Path("category") category: String



SUCCESS

`{

    "success": true,
    "data": [
        {
            "category": "joker",
            "voteNum": 100
        }
    ]
}`

# Article
## 1. [POST]게시글 작성(/articles/writeArticle)


@Header("Content-Type") content_type:String,

@Body() body:JsonObject


BODY

`{

	"category":"horror",
	"articleIdx":"9",
	"userIdx":"3",
	"likeNum":9,
	"photo":"https://www.google.com/imgres?imgurl=https%3A%2F%2Fimages2.minutemediacdn.com%2Fimage%2Fupload%2Fc_crop%2Ch_1079%2Cw_1920%2Cx_0%2Cy_77%2Ff_auto%2Cq_auto%2Cw_1100%2Fv1571769734%2Fshape%2Fmentalfloss%2F604126-warner_bros.-pennywise.jpg&imgrefurl=http%3A%2F%2Fmentalfloss.com%2Farticle%2F604126%2Ffavorite-horror-movie-villains-by-state&docid=S2hPT6jp_opTRM&tbnid=cilcFG62FV5U1M%3A&vet=10ahUKEwiF6p6PnczlAhWxyosBHe4RBBYQMwhIKAIwAg..i&w=1100&h=618&client=safari&bih=741&biw=1324&q=horror&ved=0ahUKEwiF6p6PnczlAhWxyosBHe4RBBYQMwhIKAIwAg&iact=mrc&uact=8",
	"title":"look at me!",
        "time": 550
}`

RESPONSE

`{

    "success": true,
    "message": "목록 생성 성공",
    "data": {
        "category": "horror",
        "articleIdx": "9",
        "userIdx": "3",
        "likeNum": 9,
        "photo": "https://www.google.com/imgres?imgurl=https%3A%2F%2Fimages2.minutemediacdn.com%2Fimage%2Fupload%2Fc_crop%2Ch_1079%2Cw_1920%2Cx_0%2Cy_77%2Ff_auto%2Cq_auto%2Cw_1100%2Fv1571769734%2Fshape%2Fmentalfloss%2F604126-warner_bros.-pennywise.jpg&imgrefurl=http%3A%2F%2Fmentalfloss.com%2Farticle%2F604126%2Ffavorite-horror-movie-villains-by-state&docid=S2hPT6jp_opTRM&tbnid=cilcFG62FV5U1M%3A&vet=10ahUKEwiF6p6PnczlAhWxyosBHe4RBBYQMwhIKAIwAg..i&w=1100&h=618&client=safari&bih=741&biw=1324&q=horror&ved=0ahUKEwiF6p6PnczlAhWxyosBHe4RBBYQMwhIKAIwAg&iact=mrc&uact=8",
        "title": "look at me!",
        "time": 550
    }
}`

## 2. [GET]실시간 급상승 게시물 조회(/articles/)

@Header("Content-Type") content_type:String

RESPONSE

`{

    "success": true,
    "message": "게시글 조회 성공",
    "data": [
        {
            "category": "joker",
            "articleIdx": "1",
            "userIdx": "10",
            "likeNum": "4",
            "photo": "https://www.google.com/url?sa=i&rct=j&q=&esrc=s&source=images&cd=&ved=2ahUKEwia29yyjczlAhWT7WEKHSH1C2kQjRx6BAgBEAQ&url=https%3A%2F%2Fwww.digitalspy.com%2Fmovies%2Fa29384592%2Fjoker-batman-twist-related-explained%2F&psig=AOvVaw2pMiQY2lQdooaBbZTfEV1n&ust=1572803939205593",
            "title": "good",
            "time": 270
        },
        {
            "category": "horror",
            "articleIdx": "2",
            "userIdx": "20",
            "likeNum": "8",
            "photo": "",
            "title": "comeon"
        },
        {
            "category": "horror",
            "articleIdx": "9",
            "userIdx": "3",
            "likeNum": 9,
            "photo": "https://www.google.com/imgres?imgurl=https%3A%2F%2Fimages2.minutemediacdn.com%2Fimage%2Fupload%2Fc_crop%2Ch_1079%2Cw_1920%2Cx_0%2Cy_77%2Ff_auto%2Cq_auto%2Cw_1100%2Fv1571769734%2Fshape%2Fmentalfloss%2F604126-warner_bros.-pennywise.jpg&imgrefurl=http%3A%2F%2Fmentalfloss.com%2Farticle%2F604126%2Ffavorite-horror-movie-villains-by-state&docid=S2hPT6jp_opTRM&tbnid=cilcFG62FV5U1M%3A&vet=10ahUKEwiF6p6PnczlAhWxyosBHe4RBBYQMwhIKAIwAg..i&w=1100&h=618&client=safari&bih=741&biw=1324&q=horror&ved=0ahUKEwiF6p6PnczlAhWxyosBHe4RBBYQMwhIKAIwAg&iact=mrc&uact=8",
            "title": "look at me!",
            "time": 800
        }
    ]
}`

## 3. [GET]게시글 작성(/articles/time)

@Header("Content-Type") content_type:String

RESPONSE

`{

    "success": true,
    "message": "실시간 급상승 게시물 검색 성공",
    "data": [
        {
            "category": "Joker",
            "articleIdx": "3",
            "userIdx": "",
            "likeNum": "145",
            "photo": "https://i.ytimg.com/vi/votcOf5cYCM/maxresdefault.jpg",
            "title": "Why so serious?",
            "time": 550
        },
        {
            "category": "Joker",
            "articleIdx": "5",
            "userIdx": "",
            "likeNum": "95",
            "photo": "https://i.pinimg.com/originals/46/57/4f/46574f036dffa8a296ff0fad7730a8f9.jpg",
            "title": "Keep your eyes down",
            "time": 900
        },
        {
            "category": "Joker",
            "articleIdx": "2",
            "userIdx": "",
            "likeNum": "15",
            "photo": "https://static.independent.co.uk/s3fs-public/thumbnails/image/2018/06/06/10/jared-leto-joker.jpg",
            "title": "WTF!!",
            "time": 670
        }
    ]
}`

## 4. [GET]특정 카테고리 게시글 조회(/articles/{category})

@Header("Content-Type") content_type: String,

@Path("category") category: String

RESPONSE

`{

    "success": true,
    "data": [
        {
            "category": "Joker",
            "articleIdx": "1",
            "userIdx": "",
            "likeNum": "178",
            "photo": "https://i2.wp.com/metro.co.uk/wp-content/uploads/2019/10/PRI_90103786.jpg?quality=90&strip=all&zoom=1&resize=644%2C362&ssl=1",
            "title": "I'm the best",
            "time": 200
        },
        {
            "category": "Joker",
            "articleIdx": "2",
            "userIdx": "",
            "likeNum": "15",
            "photo": "https://static.independent.co.uk/s3fs-public/thumbnails/image/2018/06/06/10/jared-leto-joker.jpg",
            "title": "WTF!!",
            "time": 670
        }
    ]
}`

## 5. [PUT]좋아요 누른 게시물 좋아요+1(/articles/like)

@Part("likeNum") likeNum: RequestBody

BODY

`{

	"articleIdx":"3"
}`


RESPONSE

`{

    "success": true,
    "message": "게시글 수정 성공",
    "data": [
        {
            "category": "Joker",
            "articleIdx": "1",
            "userIdx": "",
            "likeNum": "178",
            "photo": "https://i2.wp.com/metro.co.uk/wp-content/uploads/2019/10/PRI_90103786.jpg?quality=90&strip=all&zoom=1&resize=644%2C362&ssl=1",
            "title": "I'm the best",
            "time": 200
        },
        {
            "category": "Joker",
            "articleIdx": "2",
            "userIdx": "",
            "likeNum": "15",
            "photo": "https://static.independent.co.uk/s3fs-public/thumbnails/image/2018/06/06/10/jared-leto-joker.jpg",
            "title": "WTF!!",
            "time": 670
        },
        {
            "category": "Joker",
            "articleIdx": "3",
            "userIdx": "",
            "likeNum": "145",
            "photo": "https://i.ytimg.com/vi/votcOf5cYCM/maxresdefault.jpg",
            "title": "Why so serious?",
            "time": 550
        },
        {
            "category": "Joker",
            "articleIdx": "4",
            "userIdx": "",
            "likeNum": "1201",
            "photo": "https://movies-b26f.kxcdn.com/wp-content/uploads/2019/10/batmanjokerburtonbanner.jpg",
            "title": "I love ketchup!",
            "time": 300
        },
        {
            "category": "Joker",
            "articleIdx": "5",
            "userIdx": "",
            "likeNum": "95",
            "photo": "https://i.pinimg.com/originals/46/57/4f/46574f036dffa8a296ff0fad7730a8f9.jpg",
            "title": "Keep your eyes down",
            "time": 900
        }
    ]
}`

## 6. [GET]최근 등록된 게시물 조회(/articles/recent)

@Header("Content-Type") content_type:String

RESPONSE

`{

    "success": true,
    "message": "최신순 게시물 검색 성공",
    "data": [
        {
            "category": "Joker",
            "articleIdx": "5",
            "userIdx": "",
            "likeNum": 89,
            "photo": "https://i.pinimg.com/originals/46/57/4f/46574f036dffa8a296ff0fad7730a8f9.jpg",
            "title": "Keep your eyes down",
            "time": 900
        },
        {
            "category": "Joker",
            "articleIdx": "2",
            "userIdx": "",
            "likeNum": 334,
            "photo": "https://static.independent.co.uk/s3fs-public/thumbnails/image/2018/06/06/10/jared-leto-joker.jpg",
            "title": "WTF!!",
            "time": 670
        },
        {
            "category": "Joker",
            "articleIdx": "3",
            "userIdx": "",
            "likeNum": 210,
            "photo": "https://i.ytimg.com/vi/votcOf5cYCM/maxresdefault.jpg",
            "title": "Why so serious?",
            "time": 550
        },
        {
            "category": "Joker",
            "articleIdx": "4",
            "userIdx": "",
            "likeNum": 152,
            "photo": "https://movies-b26f.kxcdn.com/wp-content/uploads/2019/10/batmanjokerburtonbanner.jpg",
            "title": "I love ketchup!",
            "time": 300
        },
        {
            "category": "Joker",
            "articleIdx": "1",
            "userIdx": "",
            "likeNum": 632,
            "photo": "https://static01.nyt.com/images/2019/10/09/arts/joker-anatomy2/joker-anatomy2-videoSixteenByNineJumbo1600.jpg",
            "title": "I'm the best",
            "time": 200
        }
    ]
}`

## 7. [GET]인기 상위 10 게시물 조회(/articles/top10)

@Header("Content-Type") content_type:String

RESPONSE

`{

    "success": true,
    "message": "Top 10 게시물 검색 성공",
    "data": [
        {
            "category": "Joker",
            "articleIdx": "1",
            "userIdx": "",
            "likeNum": 632,
            "photo": "https://static01.nyt.com/images/2019/10/09/arts/joker-anatomy2/joker-anatomy2-videoSixteenByNineJumbo1600.jpg",
            "title": "I'm the best",
            "time": 200
        },
        {
            "category": "Joker",
            "articleIdx": "2",
            "userIdx": "",
            "likeNum": 334,
            "photo": "https://static.independent.co.uk/s3fs-public/thumbnails/image/2018/06/06/10/jared-leto-joker.jpg",
            "title": "WTF!!",
            "time": 670
        },
        {
            "category": "Joker",
            "articleIdx": "3",
            "userIdx": "",
            "likeNum": 210,
            "photo": "https://i.ytimg.com/vi/votcOf5cYCM/maxresdefault.jpg",
            "title": "Why so serious?",
            "time": 550
        },
        {
            "category": "Joker",
            "articleIdx": "4",
            "userIdx": "",
            "likeNum": 152,
            "photo": "https://movies-b26f.kxcdn.com/wp-content/uploads/2019/10/batmanjokerburtonbanner.jpg",
            "title": "I love ketchup!",
            "time": 300
        },
        {
            "category": "Joker",
            "articleIdx": "5",
            "userIdx": "",
            "likeNum": 89,
            "photo": "https://i.pinimg.com/originals/46/57/4f/46574f036dffa8a296ff0fad7730a8f9.jpg",
            "title": "Keep your eyes down",
            "time": 900
        }
    ]
}`