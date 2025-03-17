[API 명세서.pdf](https://github.com/user-attachments/files/19239881/API.pdf)

<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/user/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/user/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;
	mso-ruby-visibility:none;}
col
	{mso-width-source:auto;
	mso-ruby-visibility:none;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"맑은 고딕", monospace;
	mso-font-charset:129;
	mso-number-format:General;
	text-align:general;
	vertical-align:middle;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl65
	{white-space:normal;}
ruby
	{ruby-align:left;}
rt
	{color:windowtext;
	font-size:8.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"맑은 고딕", monospace;
	mso-font-charset:129;
	mso-char-type:none;
	display:none;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">


담당자 | 진행상황 | method | 기능 | 권한 | URL | request header | response header | request | response
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
현지 노 | 시작 전 | POST | 회원가입 | ALL | /api/v1/auth/signup | Content-Type:   application/json     X-B3-TraceId: Trace ID                 // Zipkin 추적 ID     X-B3-SpanId: Span ID                   // Zipkin 작업 단위 ID     X-B3-Sampled: true                     // 추적 데이터 전송 여부 |   | {     "username": "string",     "password": "string",     "nickname": "string",     "slackId": "string",     "email": "string",     "role": "string"                           } | {     "message": "string",     "statusCode": 201,     "data": {     "username": "string",     "nickname": "string",     "slackId": "string",     "email": "string",     "role": "string",     "isDeleted": false,     "createdAt": "ISO 8601",     "createdBy": "string",     "updatedAt": "ISO 8601 null",     "updatedBy": "string null",     "deletedAt": "ISO 8601 null",     "deletedBy": "string null"     }     }
현지 노 | 시작 전 | POST | 로그인 | ALL | /api/v1/auth/signin | Content-Type:   application/json     X-B3-TraceId: Trace ID     X-B3-SpanId: Span ID     X-B3-Sampled: true |   | {       "username":   "string",           "password":   "string"     } | {     "message": "string",     "statusCode": 200,     "accessToken": "jwt-access-token",     "refreshToken": "jwt-refresh-token",     "data": {     "username": "string",     "role": "string"     }     }
현지 노 | 시작 전 | POST | Refresh 토큰 재발급 | ALL | /api/v1/auth/refresh | Authorization: Bearer   {accessToken} |   | {     "refreshToken": "string"     } | {     "message": "string",     "statusCode": 200,     "accessToken": "jwt-access-token",     "refreshToken": "jwt-refresh-token",     "data": {     "username": "string",     "role": "string"     }     }
현지 노 | 시작 전 | GET | 사용자 정보 조회 (마스터) | MASTER | /api/v1/users/{userId} | Authorization: Bearer   {accessToken}    // JWT 토큰에서 username과   role 추출     X-B3-TraceId: Trace ID     X-B3-SpanId: Span ID     X-B3-Sampled: true |   |   | {     "message": "string",     "statusCode": 200,     "data": {     "username": "string",     "slackId": "string",     "role": "string",     "deletedAt": "ISO 8601 null",     "deletedBy": "string null",     "createdAt": "ISO 8601",     "createdBy": "string",     "updatedAt": "ISO 8601 null",     "updatedBy": "string null"     }     }
현지 노 | 시작 전 | GET | 사용자 정보 조회 (본인) | COMPANY, DRIVER, HUB | /api/v1/users/my | Authorization: Bearer {accessToken} | {     "message": "string",     "statusCode": 200,     "data": {     "userId": "UUID",     "userName": "string",     "slackId": "string",     "role": "string",     "createdAt": "ISO 8601 datetime",     "updatedAt": "ISO 8601 datetime",     "createdBy": "string",     "updatedBy": "string \| null"     }     }
현지 노 | 시작 전 | GET | 사용자 목록 조회 (검색, 정렬, 페이지네이션 포함) | MASTER | /api/v1/users?page=1&size=3 | Authorization: Bearer   {accessToken}     X-B3-TraceId: Trace ID     X-B3-SpanId: Span ID     X-B3-Sampled: true |   |   | {     "message": "string",     "statusCode": 200,     "data": [     {     "username": "string",     "slackId": "string",     "role": "string",     "deletedAt": "ISO 8601 null",     "deletedBy": "string null",     "createdAt": "ISO 8601",     "createdBy": "string",     "updatedAt": "ISO 8601 null",     "updatedBy": "string null"     }     ],     "totalCount": "number",     "currentPage": "number",     "perPage": "number"     }
현지 노 | 시작 전 | PUT | 사용자 수정 | MASTER | /api/v1/users/{userId} | Authorization: Bearer   {accessToken}     Content-Type: application/json     X-B3-TraceId: Trace ID     X-B3-SpanId: Span ID     X-B3-Sampled: true |   | {     "slackId": "string"     } | {     "message": "string",     "statusCode": 200,     "data": {     "username": "string",     "slackId": "string",     "role": "string",     "deletedAt": "ISO 8601 null",     "deletedBy": "string null",     "createdAt": "ISO 8601",     "createdBy": "string",     "updatedAt": "ISO 8601",     "updatedBy": "string"     }     }
현지 노 | 시작 전 | DELETE | 사용자 탈퇴 | MASTER | /api/v1/users/{userId} | Authorization: Bearer   {accessToken}     X-B3-TraceId: Trace ID     X-B3-SpanId: Span ID     X-B3-Sampled: true |   |   | 204 No Content



</body>

</html>
