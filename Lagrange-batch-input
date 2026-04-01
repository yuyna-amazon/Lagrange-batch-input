// ==UserScript==
// @name         Lagrange batch input
// @namespace    https://github.com/yuyna-amazon/Lagrange-batch-input
// @version      1.0
// @author       yuyna
// @icon         https://www.google.com/s2/favicons?sz=64&domain=amazon.com
// @description  LagrangeのOUTBOUNDに一括入力
// @match        https://throughput-nrt.nrt.proxy.amazon.com/SFK1/lagrange/*
// @updateURL    https://raw.githubusercontent.com/yuyna-amazon/Lagrange-batch-input/main/Lagrange-batch-input.user.js
// @downloadURL  https://raw.githubusercontent.com/yuyna-amazon/Lagrange-batch-input/main/Lagrange-batch-input.user.js
// @grant        none
// ==/UserScript==

(function() {
    'use strict';

    // === UIスタイル（CSS） ===
    const style = document.createElement('style');
    style.textContent = '.bulk-input-ui { position: fixed; top: 10px; right: 10px; background: white; padding: 10px; border: 1px solid #ccc; border-radius: 4px; box-shadow: 0 2px 5px rgba(0,0,0,0.2); z-index: 9999; display: flex; gap: 5px; align-items: center; font-family: Arial, sans-serif; } .bulk-input-ui input { padding: 5px; width: 100px; border: 1px solid #999; border-radius: 3px; } .bulk-input-ui button { padding: 5px 10px; background: #0073bb; color: white; border: none; border-radius: 3px; cursor: pointer; } .bulk-input-ui button:hover { background: #005d8f; }';
    document.head.appendChild(style);

    // === UI要素の作成 ===
    const uiContainer = document.createElement('div');
    uiContainer.className = 'bulk-input-ui';
    
    const inputField = document.createElement('input');
    inputField.type = 'number';
    inputField.id = 'bulkInputValue';
    inputField.placeholder = '値を入力';
    inputField.min = '0';
    
    const applyButton = document.createElement('button');
    applyButton.id = 'bulkInputApply';
    applyButton.textContent = '一括入力';
    
    uiContainer.appendChild(inputField);
    uiContainer.appendChild(applyButton);
    document.body.appendChild(uiContainer);

    // === 入力欄を検出する関数（ID判別版） ===
    function findTargetInputs() {
        // テーブルを検索（メインドキュメント）
        var table = document.querySelector('table');
        var context = document;
        
        // iframe内も検索
        if (!table) {
            var iframes = Array.from(document.querySelectorAll('iframe'));
            for (var i = 0; i < iframes.length; i++) {
                try {
                    var doc = iframes[i].contentDocument || iframes[i].contentWindow.document;
                    table = doc.querySelector('table');
                    if (table) {
                        context = doc;
                        break;
                    }
                } catch (e) {
                    // クロスオリジン制約でアクセスできない場合は無視
                }
            }
        }

        if (!table) {
            return [];
        }

        // IDが "OUTBOUND" で始まり、mainProcessクラスを持つ入力欄を全て検索
        var allInputs = Array.from(table.querySelectorAll('input.mainProcess'));
        var inputs = [];
        
        for (var i = 0; i < allInputs.length; i++) {
            var input = allInputs[i];
            var inputId = input.id || '';
            
            // IDが "OUTBOUND" で始まるかチェック（大文字小文字区別なし）
            var isOutbound = inputId.toUpperCase().indexOf('OUTBOUND') === 0;
            
            if (!isOutbound) {
                continue;
            }
            
            // チェックボックスやラジオボタンを除外
            var inputType = input.type || 'text';
            if (inputType === 'checkbox' || inputType === 'radio' || inputType === 'hidden' || inputType === 'submit' || inputType === 'button') {
                continue;
            }
            
            var isEmpty = input.value.trim() === '';
            var isEditable = !input.disabled && !input.readOnly;
            
            // 条件: 空白・編集可能
            if (isEmpty && isEditable) {
                inputs.push(input);
            }
        }

        return inputs;
    }

    // === 一括適用ボタンのイベント ===
    document.getElementById('bulkInputApply').addEventListener('click', function() {
        var value = document.getElementById('bulkInputValue').value.trim();
        
        if (value === '') {
            alert('❌ 値を入力してください');
            return;
        }

        var inputs = findTargetInputs();
        
        if (inputs.length === 0) {
            alert('❌ OUTBOUND行の空白入力欄が見つかりません');
            return;
        }

        // 入力値を適用
        var successCount = 0;
        for (var i = 0; i < inputs.length; i++) {
            var input = inputs[i];
            try {
                input.value = value;
                
                // 各種イベントを発火
                input.dispatchEvent(new Event('input', { bubbles: true }));
                input.dispatchEvent(new Event('change', { bubbles: true }));
                input.dispatchEvent(new Event('blur', { bubbles: true }));
                
                // ネイティブのsetterを使用
                var nativeInputValueSetter = Object.getOwnPropertyDescriptor(window.HTMLInputElement.prototype, 'value').set;
                nativeInputValueSetter.call(input, value);
                
                successCount++;
            } catch (error) {
                console.error('入力欄への適用エラー:', error, input);
            }
        }

        alert('✅ 値 "' + value + '" を ' + successCount + ' 個の入力欄に適用しました');
        console.log('適用完了: ' + successCount + '/' + inputs.length + ' 個の入力欄に値 "' + value + '" を設定');
    });

    // === Enterキーで適用 ===
    document.getElementById('bulkInputValue').addEventListener('keypress', function(e) {
        if (e.key === 'Enter') {
            document.getElementById('bulkInputApply').click();
        }
    });

    // === 初期化完了メッセージ ===
    console.log('✅ Amazon Throughput Bulk Input スクリプト読み込み完了');

})();
