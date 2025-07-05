## 修改minio配置
找到位置:
![image](https://github.com/user-attachments/assets/6e3c324a-b051-40c7-a5fc-6adabe9e74af)
> 如果你是跟着部署文档配置的那么你应该配置是以下：

```json

{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "AWS": [
                    "*"
                ]
            },
            "Action": [
                "s3:GetBucketLocation"
            ],
            "Resource": [
                "arn:aws:s3:::blog"
            ]
        },
        {
            "Effect": "Allow",
            "Principal": {
                "AWS": [
                    "*"
                ]
            },
            "Action": [
                "s3:ListBucket"
            ],
            "Resource": [
                "arn:aws:s3:::blog"
            ],
            "Condition": {
                "StringEquals": {
                    "s3:prefix": [
                        "*"
                    ]
                }
            }
        },
        {
            "Effect": "Allow",
            "Principal": {
                "AWS": [
                    "*"
                ]
            },
            "Action": [
                "s3:GetObject"
            ],
            "Resource": [
                "arn:aws:s3:::blog/**"
            ]
        }
    ]
}

```

## 添加minio实现防盗链配置

```json
            "Condition": {
                "StringLike": {
                    "aws:Referer": [
                        "http://localhost:99/"
                    ]
                }
            }

```

> "http://localhost:99/" 是允许图片加载的地址，可以多个 `,` 隔开

## 完整配置

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "AWS": [
                    "*"
                ]
            },
            "Action": [
                "s3:GetBucketLocation"
            ],
            "Resource": [
                "arn:aws:s3:::blog"
            ]
        },
        {
            "Effect": "Allow",
            "Principal": {
                "AWS": [
                    "*"
                ]
            },
            "Action": [
                "s3:ListBucket"
            ],
            "Resource": [
                "arn:aws:s3:::blog"
            ],
            "Condition": {
                "StringEquals": {
                    "s3:prefix": [
                        "*"
                    ]
                }
            }
        },
        {
            "Effect": "Allow",
            "Principal": {
                "AWS": [
                    "*"
                ]
            },
            "Action": [
                "s3:GetObject"
            ],
            "Resource": [
                "arn:aws:s3:::blog/**"
            ],
            "Condition": {
                "StringLike": {
                    "aws:Referer": [
                        "http://localhost:99/"
                    ]
                }
            }
        }
    ]
}

```

## 最后

防盗链只是预防盗链或恶意利用图片刷流量的手段之一，并不是能完全防范，只要对防盗链机制了解，也能轻松绕过，**防君子不防小人**，本篇文章说的是用minio自带的配置来做防盗链，好处是简单，没有学习成本，当然防盗链也可以在其他地方实现，如nginx、filter，但是大多数实现原理都大同小异，只是拦截的位置不同😉，还有注意上面配置多个网站用`,`（英文）分割，最后一个网站地址后面没有`,`，切记！！！



