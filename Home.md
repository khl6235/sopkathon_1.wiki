
# **Base URL**

***



# Users
회원가입

로그인

# Category

## 1. [GET]전체 카테고리 조회(/categories/)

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

BODY

`{

	"category":"horror",
	"articleIdx":"9",
	"userIdx":"3",
	"likeNum":9,
	"photo":"https://www.google.com/imgres?imgurl=https%3A%2F%2Fimages2.minutemediacdn.com%2Fimage%2Fupload%2Fc_crop%2Ch_1079%2Cw_1920%2Cx_0%2Cy_77%2Ff_auto%2Cq_auto%2Cw_1100%2Fv1571769734%2Fshape%2Fmentalfloss%2F604126-warner_bros.-pennywise.jpg&imgrefurl=http%3A%2F%2Fmentalfloss.com%2Farticle%2F604126%2Ffavorite-horror-movie-villains-by-state&docid=S2hPT6jp_opTRM&tbnid=cilcFG62FV5U1M%3A&vet=10ahUKEwiF6p6PnczlAhWxyosBHe4RBBYQMwhIKAIwAg..i&w=1100&h=618&client=safari&bih=741&biw=1324&q=horror&ved=0ahUKEwiF6p6PnczlAhWxyosBHe4RBBYQMwhIKAIwAg&iact=mrc&uact=8",
	"title":"look at me!"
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
        "title": "look at me!"
    }
}`

## 2. [GET]게시글 작성(/articles/)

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
            "title": "good"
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
            "title": "look at me!"
        }
    ]
}`