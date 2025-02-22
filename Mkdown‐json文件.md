初始的数据提取信息，分别是对姓名、求职意向、个人信息(性别、民族、年龄、联系方式、邮箱)、教育背景、技能、证书、工作经历、自我总结。同时目前仅支持一页简历，多页简历，还不知道怎么设置
```json
# 初始化 JSON 数据结构
    data = {
        "name": "",
        "job_intention": "",
        "personal_info": {
            "gender": "",
            "ethnicity": "",
            "age": "",
            "contact": "",
            "email": ""
        },
        "education": [],
        "skills": [],
        "certificates": [],
        "work_experience": [],
        "self_evaluation": ""
    }

    # 键名映射表
    key_mapping = {
        "性别": "gender",
        "民族": "ethnicity",
        "年龄": "age",
        "联系方式": "contact",
        "邮箱": "email"
    }
```