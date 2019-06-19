# Group

- List
- Detail
- Create
- 탈퇴 - 그룹장 탈퇴 시 Delete

- GroupSetting Update : 출석 벌금 가격 - 그룹장만



# Meeting

- List
- Detail
- Create
- Delete



# Policy

- List
- Detail
- Create - 그룹장만
- Delete - 그룹장만
- Update : Meeting 내에서, 그룹장만 가능



# Attendance

- Update : Meeting 내에서, 그룹장만 가능
- 





# Todo

- Group owner 변경, StartTime, FinishTime, 무슨 요일 - GroupSetting Page

- 모든 List를 볼 수 있는 Page, 앞으로 다가올 미팅 3개만 띄우고, 
- 더보기 누르면 3개씩 더 가져오기
- => Meeting 목록, 공지목록 (최근꺼 3개부터)



- Meeting은 공지 다나오게

- Detail Page에서 뒤로가기 할 때 어떤 페이지(List거나, Detail이거나)로 갈지



- 벌금 누르면 PolicyList로, 0원 누르면 MyPolicyList로

- Policy



- 그룹 생성시, StartTime, FinishTime, 무슨 요일
- 





# Pages

## 1. LoginFormPage (login/)

- API

  - login/ POST
    - username
    - password
- Link

  - RegisterFormPage



## 2. RegisterFormPage (register/)

- API

  - register/ POST
    - username
    - password
    - nickname
  
- Link

  - LoginFormPage

- Redirect

  - LoginFormPage

    

## 3. GroupListPage (groups/)

- API
  - groups/ GET
  - join_group/?groupId=:groupId GET
  - logout/ POST
- Link
  - GroupDetailPage
  - GroupFormPage
  - UserSettingPage



## 4. UserSettingPage (user_setting/)

- API
  - user_setting/ PUT
    - nickname
  - signout/ POST
- Link
  - GroupListPage
- Redirect
  - GroupListPage



## 5. GroupFormPage (groups/new/)

- API
  - groups/ POST
    - name
    - info
- Link
  - GroupListPage
- Redirect
  - GroupListPage



## 6. GroupDetailPage (groups/:groupId/)

- API
  - groups/:groupId/ GET
  - groups/:groupId/ DELETE
  - meetings_few/?groupId=:groupId&num=:num GET
  - group_notices_few/?groupId=:groupId&num:num GET
  - get_sum/ GET
- Link
  - ChattingPage
  - CloudStoragePage
  - GroupSettingPage (optional)
  - MeetingListPage
  - MeetingDetailPage
  - GroupNoticeListPage
  - GroupNoticeDetailPage
  - PolicyListPage
  - MyPolicyListPage
- Redirect
  - GroupListPage



## 7. ChattingPage (chatting/)

- API
  - ???
- Link
  - GroupDetailPage



## 8. CloudStoragePage (cloud_storage/)

- API
  - ???
- Link
  - GroupDetailPage



## 9. GroupSettingPage (group_setting/)

- API
  - openclose_group/ GET
  - set_attendance_fine/ GET
- Link
  - GroupDetailPage
- Redirect
  - GroupDetailPage



## 10. MeetingListPage (meetings/) #

- API
  - meetings/?groupId=:groupId GET
- Link
  - MeetingFormPage
  - MeetingDetailPage
  - GroupDetailPage



## 11. MeetingDetailPage (meetings/:meetingId/)

- API
  - meetings/:meetingId/ GET
  - meetings/:meetingId/ DELETE (optional)
  - meeting_notices/?meetingId=:meetingId GET
  - my_fines/?meetingId=:meetingId GET
- Link
  - GroupDetailPage / MeetingListPage
  - MeetingNoticeDetailPage
  - MeetingNoticeFormPage
  - MeetingPolicyManagePage (optional)



## 12. MeetingFormPage (meetings/new/)

- API
  - meetings/?groupId=:groupId POST
    - time
    - info
- Link
  - MeetingDetailPage
- Redirect
  - MeetingDetailPage



## 13. GroupNoticeListPage (group_notices/)

- API
  - group_notices/?groupId=:groupId GET
- Link
  - GroupDetailPage
  - GroupNoticeDetailPage
  - GroupNoticeFormPage



## 14. GroupNoticeDetailPage (group_notices/:groupNoticeId/)

- API
  - group_notices/:groupNoticeId/ GET
  - group_notices/:groupNoticeId/ DELETE
- Link
  - GroupNoticeListPage / GroupDetailPage



## 15. GroupNoticeFormPage (group_notices/new/)

- API

  - group_notices/ POST
    - title
    - contents

- Link

  - GroupNoticeListPage

- Redirect

  - GroupNoticeListPage
  
    

## 16. PolicyListPage (policies/)

- API
  - policies/?groupId=:groupId GET
- Link
  - GroupDetailPage
  - PolicyDetailPage
  - PolicyFormPage



## 17. PolicyDetailPage (policies/:policyId/)

- API
  - policies/:policyId/ GET
  - policies/:policyId/ DELETE (optional)
- Link
  - PolicyUpdatePage
  - PolicyListPage
- Redirect
  - PolicyListPage



## 18. PolicyFormPage (policies/new/)

- API
  - policies/ POST
    - name
    - info
    - amount
- Link
  - PolicyListPage
- Redirect
  - PolicyListPage



## 19. PolicyUpdatePage (polcies/edit/)

- API
  - policies/:policyId/ PUT
    - name
    - info
    - amoun
- Link
  - PolicyDetailPage
- Redirect
  - PolicyDetailPage



## 20. MyPolicyListPage (my_policies/)

- API
  - my_group_fines/?groupId=:groupId GET
- Link
  - GroupDetailPage



## 21. MeetingNoticeDetailPage (meeting_notices/:meetingNoticeId/)

- API
  - meeting_notices/:meetingNoticeId/ GET
  - meeting_notices/:meetingNoticeId/ DELETE (optional)

- Link

  - MeetingDetailPage

- Redirect

  - MeetingDetailPage

    

## 22. MeetingNoticeFormPage (meeting_notices/new/)

- API
  - meeting_notices/?meetingId=:meetingId POST
    - title
    - contents
- Link
  - MeetingDetailPage
- Redirect
  - MeetingDetailPage



## 23. MeetingPolicyManagePage (policy_check/) #

- API
  - meeting_policies/?meetingId=:meetingId GET
  - update_policies/?policyId=:policyId&userId=:userId GET
- Link
  - MeetingDetail







