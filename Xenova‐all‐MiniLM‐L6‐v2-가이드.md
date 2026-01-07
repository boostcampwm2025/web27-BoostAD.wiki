
### 모델 설명 및 시작 가이드

**Node.js(server-side)에서 사용하는 방법**
https://huggingface.co/docs/transformers.js/tutorials/node

**사용할 모델에 대한 설명**
https://huggingface.co/Xenova/all-MiniLM-L6-v2

### 라이브러리 코드 분석

기존 가이드로는 정확히 어떤 과정으로 임베딩 모델이 반환되고 해당 모델에 매개변수가 어떻게 들어가고 어떤 객체가 반환되는지 파악이 힘들어서 직접 관련 파일을 분석함

코드를 살펴보면 `const SUPPORTED_TASKS` 다음과 같이 라이브러리가 지원하는 모든 기능의 매핑 장부가 존재한다.

**모델 분류**
- 텍스트 처리 모델
- 오디오 처리 모델
- 이미지/비전 처리 모델

이 중에서
```js
// This task serves as a useful interface for dealing with sentence-transformers (https://huggingface.co/sentence-transformers).

    "feature-extraction": {

        "tokenizer": AutoTokenizer,

        "pipeline": FeatureExtractionPipeline,

        "model": AutoModel,

        "default": {

            // TODO: replace with original

            // "model": "sentence-transformers/all-MiniLM-L6-v2",

            "model": "Xenova/all-MiniLM-L6-v2",

        },

        "type": "text",

    },
```

이 모델을 사용할 것이다. 이유는 모델 비교에서 작성해놨다. 

!!!

이후 예제에 따라서 `pipeline` 메서드를 사용해서 모델을 불러오게 되면

```ts
export async function pipeline(

    task,

    model = null,

    ...

) {

    // Helper method to construct pipeline

  

    // Apply aliases

    // @ts-ignore

    task = TASK_ALIASES[task] ?? task;

  

    // Get pipeline info

    const pipelineInfo = SUPPORTED_TASKS[task.split('_', 1)[0]];
    
    ...
    
    const pipelineClass = pipelineInfo.pipeline;
    
    ...
    
    return new pipelineClass(results);
```

여기서 `Super`메서드로 부모 클래스에 매개변수 값들을 넘겨줘서 `constructor`를 호출하는데

```ts
/**

 * The Pipeline class is the class from which all pipelines inherit.

 * Refer to this class for methods shared across different pipelines.

 * @extends Callable

 */

export class Pipeline extends Callable {

    /**

     * Create a new Pipeline.

     * @param {Object} options An object containing the following properties:

     * @param {string} [options.task] The task of the pipeline. Useful for specifying subtasks.

     * @param {PreTrainedModel} [options.model] The model used by the pipeline.

     * @param {PreTrainedTokenizer} [options.tokenizer=null] The tokenizer used by the pipeline (if any).

     * @param {Processor} [options.processor=null] The processor used by the pipeline (if any).

     */

    constructor({ task, model, tokenizer = null, processor = null }) {

        super();

        this.task = task;

        this.model = model;

        this.tokenizer = tokenizer;

        this.processor = processor;

    }

...

}
```

각 지연변수에 값을 넘겨주고

```ts
export class FeatureExtractionPipeline extends (/** @type {new (options: TextPipelineConstructorArgs) => FeatureExtractionPipelineType} */ (Pipeline)) {

    /**

     * Create a new FeatureExtractionPipeline.

     * @param {TextPipelineConstructorArgs} options An object used to instantiate the pipeline.

     */

    constructor(options) {

        super(options);

    }

  

    /** @type {FeatureExtractionPipelineCallback} */

    async _call(texts, {

        pooling = /** @type {'none'} */('none'),

        normalize = false,

        quantize = false,

        precision = /** @type {'binary'} */('binary'),

    } = {}) {
```

이 `Pipeline`클래스는 또 `Callable`을 상속받고 이는 `_call` 로 함수처럼 호출 시 해당 메서드가 호출되도록 하는 `Callable Object`로 함수처럼 사용이 가능한 형태로 정의되어 있어서

```ts
/**

     * Create a new FeatureExtractionPipeline.

     * @param {TextPipelineConstructorArgs} options An object used to instantiate the pipeline.

     */

    constructor(options) {

        super(options);

    }

  

    /** @type {FeatureExtractionPipelineCallback} */

    async _call(texts, {

        pooling = /** @type {'none'} */('none'),

        normalize = false,

        quantize = false,

        precision = /** @type {'binary'} */('binary'),

    } = {}) {
    
    ...
    
    /** @type {Tensor} */
    
    ...
    
    return result;
```
함수처럼 사용 시, `async _call`메서드가 실행이 되고 `Tensor` 객체로 반환이 된다.

`Tensor` 객체 안에 들어있는 숫자(`data`)는 **다차원 공간에서의 좌표**를 의미한다.

- **원리:** 두 문장(벡터) 사이의 **각도**가 좁을수록 의미가 비슷하다고 봄
    
아까 `feature-extraction` 옵션에서 `{ normalize: true }` 로 정규화(Normalize)를 이미 했기 때문에, 복잡한 코사인 유사도 공식 필요 없이 **그냥 곱해서 더하기만 하면(내적, Dot Product)** 을 하면 된다.

### 코드에 따른 **Tensor**객체 내부 형식
```js
const sentences = ['This is an example sentence', 'Each sentence is converted'];
const output = await extractor(sentences, { pooling: 'mean', normalize: true });
console.log(output);
// Tensor {
//   dims: [ 2, 384 ],
//   type: 'float32',
//   data: Float32Array(768) [ 0.04592696577310562, 0.07328180968761444, ... ],
//   size: 768
// }
```

첫번째 인자에 배열을 넘겨주면 배열내의 요소들을 배치처리로 임베딩


### **궁금증에 대한 AI 답변**
> 
> **Q: 단어만 있어도 임베딩이 되나요?**
> 
> **네, 아주 잘 됩니다.**
> 
> 사용자님이 이해하신 대로 이 모델은 문맥을 파악하도록 훈련되었지만, **단어 하나도 "아주 짧은 문장"으로 취급**합니다. 모델은 이미 수억 개의 문서를 읽으면서 `'JavaScript'`라는 단어가 `'Web'`, `'Frontend'`, `'Code'` 같은 단어들과 함께 쓰인다는 **관계(문맥)**를 이미 뇌 속에 저장해 놨습니다. 
> 그래서 단어 하나만 던져줘도 그 단어가 가진 **의미의 좌표(Vector)**를 정확하게 찍어줍니다.

---

### 추후에 사용할 수 있는 모델

```js
"summarization": {

        "tokenizer": AutoTokenizer,

        "pipeline": SummarizationPipeline,

        "model": AutoModelForSeq2SeqLM,

        "default": {

            // TODO: replace with original

            // "model": "sshleifer/distilbart-cnn-6-6",

            "model": "Xenova/distilbart-cnn-6-6",

        },

        "type": "text",

    },
```

**`summarization` (요약)**

- **특징:** 긴 글을 읽고 핵심 내용만 추려서 짧게 다시 쓴다.
    
- **용도:** 뉴스 요약, 회의록 요약.
    
- **기본 모델:** `Xenova/distilbart-cnn-6-6` (뉴스 기사 데이터로 학습되어 요약 잘함)

> 해당 기능도 추후에 활용 가능할 거 같다고 생각함