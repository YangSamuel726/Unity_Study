- 작성자: 양사무엘
- 작성일: 2026-12-05

# Custom Package 제작

특정 범용적인 기능을 재사용 가능한 모듈로 만들어서 다른 프로젝트에서도 사용 가능하게 해주는 것. 유니티에서는 Package로 만들 수 있다.

프로젝트를 진행하다 문득 내가 만든 씬 관리 기능을 다른 데에서도 활용하면 좋을 텐데라는 생각을 했다. 그러면 이후 프로젝트 개발 시간을 줄이면서 다른 것을 배우는 데 좀 더 집중할 수 있다고 판단하여 커스텀 패키지를 만들기로 결심하였다.

## Package용 프로젝트 생성

필자는 Package 전용 프로젝트를 하나 만들기로 했다. 아무 프로젝트에서 해도 되지만, 패키지를 지속적으로 관리하고 업데이트하면서 버전 관리를 하기 위함이다.

![프로젝트 생성 이미지](./CaptureImages/PackageImage/26.12.05_01_PackageOnlyProject_Create.png)

## Custom Package 폴더 생성

이후 Packages 폴더에 폴더를 하나 생성해주었다. Unity 에디터에서는 Packages 폴더에 바로 폴더를 생성할 수 없기에 직접 접근해서 생성해주었다.

**{유니티 프로젝트 이름}/Packages/{만들 Package 이름}**
![패키지 폴더](./CaptureImages/PackageImage/26.12.05_02_PackageFolder.png)

![커스텀 폴더](./CaptureImages/PackageImage/26.12.05_03_Package-SceneToolKit.png)

폴더를 만들기는 했지만 폴더만으로는 유니티에서 패키지로 인식을 해주지 않는다.

_인식되지 않는 SceneToolkit 폴더..._ \
![인식 안 되는 내 폴더...](./CaptureImages/PackageImage/26.12.05_04_MyFolderIsNotInPackageFolder.png)

찾아보니 패키지 폴더로 인식되기 위해서는 패키지로서의 최소한의 자격이 필요하다고 하는데 그것이 `package.json` 파일이다.

추가하자마자 에디터로 달려갔지만 돌아온 것은 에러...
![json 에러](./CaptureImages/PackageImage/26.12.05_05_PackageJsonError.png)

유니티가 json을 읽고 패키지를 풀려고 했는데 안이 비어있어서 오류를 낸 것이다.

바로 다음과 같은 내용을 추가해줬다.

```json
{
  "name": "com.musol.scenetoolkit",
  "version": "0.1.0",
  "displayName": "Scene Tool Kit",
  "unity": "6000.6"
}
```
위에서 `"name"`과 `"version"` 항목은 패키지를 구성하기 위한 최소 조건이다.
`"name"` 항목은 기본적으로 `com.{본인 이름 혹은 별명}.{패키지 이름}`와 같이 작성한다. 그리고 무조건 소문자로 적어야 한다. 안 그러면 에러가 난다.

`"displayName"`은 외부에 표시되는 이름이다.

에디터로 돌아가면 그제야 패키지로 인식이 된다. \
![인식이 된 폴더](./CaptureImages/PackageImage/26.12.05_06_InPackageSuccess.png)

## 내용 구성

이제 패키지를 추가하면 사용할 수 있는 유니티 기능을 넣어보자.

Assets 폴더 안에서는 에디터 관련 기능은 `Editor` 폴더, 일반 스크립트는 `Scripts` 폴더를 만들어 넣듯이 패키지에서 스크립트도 넣는 곳이 나뉘어 있다.

에디터 관련 기능은 `Editor`, 일반 기능은 `Runtime`이라는 폴더이다. 이 폴더를 우리가 직접 만들어줘야 한다. \
![에디터런타임폴더](./CaptureImages/PackageImage/26.12.05_07_EditorRuntimeFolder.png) \
물론 에디터 관련 기능만 넣으면 `Runtime` 폴더를 빼도 되고, 일반 기능만 넣으면 `Editor` 폴더가 없어도 된다. 에셋만 있으면 둘 다 없어도 된다.

### 스크립트

이제 예시로 스크립트를 하나 만들어 보자.

```cs
using UnityEngine;

namespace Musol.SceneToolKit
{
    public class SceneTest : MonoBehaviour
    {
        public static void TestLog()
        {
            Debug.Log("이게 되네");
        }
    }
}
```
*네임스페이스는 패키지를 내려받았을 때 기존 기능들과 충돌하지 않게 하기 위해 작성했다.*

![asmdef 추가](./CaptureImages/PackageImage/26.12.05_08_asmdefCreate.png) \
`SceneTest` 스크립트를 추가함과 동시에 `Musol.SceneToolKit`이라는 asmdef 에셋도 추가해 주었다.

기본적으로 Assets 안에 있는 스크립트들은 asmdef 없이 기본 어셈블리(Assembly-CSharp)로 컴파일된다. 그렇기 때문에 asmdef 에셋을 추가해 주지 않아도 된다. 그러나 패키지는 다르다. Assets 안에 속하지 않기 때문에 본인이 직접 추가해 주어야 한다.

## 테스트
패키지에 작성한 정적 함수를 실행해 보자.
![테스트 스크립트](./CaptureImages/PackageImage/26.12.05_09_TestScript.png)
![테스트 스크립트2](./CaptureImages/PackageImage/26.12.05_10_TestScript2.png)\
using으로 네임스페이스를 참조하고 그 안에 있는 SceneTest 클래스의 정적 함수를 호출했다.

결과는? \
![테스트 결과](./CaptureImages/PackageImage/26.12.05_11_이게되네.png)\
상당히 만족스럽다.


