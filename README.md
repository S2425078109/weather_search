# weather_search
import requests
def createtoken():
    import sys
    import time
    import jwt
    private_key = """-----BEGIN PRIVATE KEY-----
    MC4CAQAwBQYDK2VwBCIEIDXZtzBZnUH6
    yYmZYalzzkZRi2pic6Uv4
    MgOtl7NHiH5
    -----END PRIVATE KEY-----"""
    payload = {
        'iat': int(time.time()) - 30,
        'exp': int(time.time()) + 900,
        'sub': '282GE58RUA'
    }
    headers = {
        'kid': 'TGWFMEVBTW'
    }
    # Generate JWT
    encoded_jwt = jwt.encode(payload, private_key, algorithm='EdDSA', headers=headers)
    # print(f"JWT:  {encoded_jwt}")
    return encoded_jwt
def check_weather():
    while True:
        location = input("请输入要查询的城市地址").strip()
        if location == '1':
            break
        else:
            token = createtoken()
            get_url = "https://k66k5qj745.re.qweatherapi.com/geo/v2/city/lookup"
            get_headers = {
                'Authorization': f'Bearer {token}'
            }
            params = {
                'location': location
            }
            geo_res = requests.get(get_url, headers=get_headers,params=params)
            geo_data = geo_res.json()
            if geo_data["code"] != "200" or len(geo_data["location"]) == 0:
                print(f"❌ 找不到该城市，请检查输入是否有误。")
                return
            # print(type(geo_data))
            # print(geo_data)
            target_city = geo_data["location"][1]
            city_id = target_city["id"]
            url = f'https://k66k5qj745.re.qweatherapi.com/v7/weather/now'
            headers = {
                "Authorization": f'Bearer {token}'
            }
            params ={
                'location': city_id
            }
            res = requests.get(url, headers=headers,params=params)
            print(res.json())
check_weather()

"""代码历程  
            1先询问ai如何完成这个项目如何得到各地的天气  得知需要进行apl调用
            2进一步了解如何apl调用   得知apl 调用就是python中的url向服务器发送指令索要数据 
            3ai告诉我需要查看开发文档  开发文档中会告诉我他们的服务器的要求 
            4了解了token 和apl key 这就相当于官方给我的通行证 这就是请求头  
            5官方文档会告诉你 如何获得 token 和apl key 也就是官方通行证 不要怀疑官方给出的开发者文档 
            6服务器会给我返回json格式的数据了解什么是 序列化 和 反序列化 序列化就是将python中的数据变成json的格式  反序列化就是将json数据返回成字典的形式 
            7熟悉requesets模块 例如 注意官方文档中的参数名称  location时  是位置参数params = 以location为键名的字典 
            8了解服务器返回的不同的状态码 
            9优化代码格式 
                        """
