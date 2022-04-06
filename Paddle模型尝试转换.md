#### (2022-04-06) Paddle2onnx转换acoustic模型到onnx
- `Paddle2onnx`: 0.9.2
- 转换代码:
    ```bash
    paddle2onnx --model_dir resources/models/speedyspeech_csmsc \
                --model_filename resources/models/speedyspeech_csmsc/speedyspeech_csmsc.pdmodel \
                --params_filename resources/models/speedyspeech_csmsc/speedyspeech_csmsc.pdiparams \
                --save_file tmp \
                --opset_version 12
    ```
- 报错信息:
    ```text
    NotImplementedError:
    There's 2 ops are not supported yet
    =========== conditional_block ===========
    =========== while ===========
    ```