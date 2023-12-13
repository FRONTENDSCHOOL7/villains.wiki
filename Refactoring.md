# 🛠️ 모달 컴포넌트 개선

사용성과 접근성을 중점으로 모달 컴포넌트의 개선 작업을 진행했습니다. 이전에는 alert와 confirm 기능이 하나의 컴포넌트에서 처리되어 사용성이 제한적이었으나, 이를 분리하여 각각의 기능이 더 직관적으로 사용될 수 있도록 변경하였습니다.

- React Portal의 적용: 기존 모달은 부모 컴포넌트의 DOM 내부에 렌더링되었지만, 포탈(Portal)을 사용함으로써 DOM 계층 구조를 벗어나 다른 위치에서 렌더링할 수 있게 되었습니다. 이는 이벤트 버블링과 z-index 관리에 유용하며, 모달을 문서의 마지막 부분에 렌더링하여 접근성을 향상시키는 데에도 도움이 됩니다.
- Modal 컴포넌트의 분리: 단일 버튼을 가진 AlertModal과 두 개의 버튼을 가진 ConfirmModal로 컴포넌트를 분리하여 기능별로 구분
- 훅의 세분화: 기존 useModal 훅을 기능별로 useAlert와 useConfirm으로 세분화하여 각 모달의 특성에 맞게 조정
- 스타일 코드 분리: 스타일 관련 코드를 Modal.style.js 파일로 분리
- 키보드 접근성 구현: useFocus 훅을 통해 키보드로 모달을 조작할 수 있게 하여 사용자 경험 개선

## 변경된 컴포넌트

📁 index.html
```html
<body>
  <div id="root"></div>
  <div id="modal-root"></div> // 모달이 표시될 HTML 요소 추가
  <script type="module" src="./src/index.jsx"></script>
</body>
```

📁 components/ConfirmModal.jsx
```jsx
import ReactDOM from 'react-dom';
import useFocus from '../../hooks/useFocus';
import { ModalOverlay, ModalContainer, ModalContent, ModalFooter, Button } from './Modal.style';

const ConfirmModal = ({ content, confirmText, cancelText, onConfirm, onCancel }) => {
  const { modalRef } = useFocus(onCancel);

  return ReactDOM.createPortal(
    <ModalOverlay onClick={onCancel}>
      <ModalContainer ref={modalRef}>
        <ModalContent>{content}</ModalContent>
        <ModalFooter>
          <Button onClick={onCancel}>{cancelText}</Button>
          <Button onClick={onConfirm}>{confirmText}</Button>
        </ModalFooter>
      </ModalContainer>
    </ModalOverlay>,
    document.getElementById('modal-root'),
  );
};

export default ConfirmModal;
```
📁 components/AlertModal.jsx
```jsx
import ReactDOM from 'react-dom';
import useFocus from '../../hooks/useFocus';
import { ModalOverlay, ModalContainer, ModalContent, ModalFooter, Button } from './Modal.style';

const AlertModal = ({ content, confirmText, onConfirm }) => {
  const { modalRef } = useFocus();

  return ReactDOM.createPortal(
    <ModalOverlay>
      <ModalContainer ref={modalRef}>
        <ModalContent>{content}</ModalContent>
        <ModalFooter>
          <Button onClick={onConfirm}>{confirmText}</Button>
        </ModalFooter>
      </ModalContainer>
    </ModalOverlay>,
    document.getElementById('modal-root'),
  );
};

export default AlertModal;
```
📁 hooks/useConfirm.js
```js
import { useState } from 'react';

const useConfirm = () => {
  const [isConfirmVisible, setIsConfirmVisible] = useState(false);
  const [confirmMessage, setConfirmMessage] = useState('');
  const [confirmAction, setConfirmAction] = useState(null);

  const showConfirm = (message, action) => {
    setConfirmMessage(message);
    setConfirmAction(() => action);
    setIsConfirmVisible(true);
  };

  const handleConfirm = () => {
    if (confirmAction) confirmAction();
    setIsConfirmVisible(false);
  };

  const handleCancel = () => {
    setIsConfirmVisible(false);
  };

  return {
    isConfirmVisible,
    confirmMessage,
    showConfirm,
    handleConfirm,
    handleCancel,
  };
};

export default useConfirm;
```
📁 hooks/useAlert.js
```js
import { useState } from 'react';

const useAlert = () => {
  const [isAlertVisible, setIsAlertVisible] = useState(false);
  const [alertMessage, setAlertMessage] = useState('');

  const showAlert = (message) => {
    setAlertMessage(message);
    setIsAlertVisible(true);
  };

  const hideAlert = () => {
    setIsAlertVisible(false);
  };

  return {
    isAlertVisible,
    alertMessage,
    showAlert,
    hideAlert,
  };
};

export default useAlert;
```
📁 hooks/useFocus.js

- 키보드 접근성 구현 → useFocus.js 커스텀 훅 생성
- tab, shift+tab 키로 포커스 이동을 모달 컴포넌트 내에서만 가능하도록 함
- esc 키 조작시 이벤트 추가

```js
import { useEffect, useRef } from 'react';

const useFocus = (onClose) => {
  const modalRef = useRef(null);
  const focusableElementsSelector =
    'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])';

  useEffect(() => {
    const focusableElements = modalRef.current.querySelectorAll(focusableElementsSelector);
    const firstElement = focusableElements[0];
    const lastElement = focusableElements[focusableElements.length - 1];

    const handleKeyDown = (event) => {
      if (event.key === 'Tab') {
        // 요소가 하나일 경우, 탭 키를 눌러도 포커스가 이동하지 않도록 처리
        if (focusableElements.length === 1) {
          event.preventDefault();
        }

        // Shift + Tab: 첫 번째 요소로 포커스 이동
        else if (event.shiftKey && document.activeElement === firstElement) {
          lastElement.focus();
          event.preventDefault();
          // Tab: 마지막 요소로 포커스 이동
        } else if (!event.shiftKey && document.activeElement === lastElement) {
          firstElement.focus();
          event.preventDefault();
        }
      }

      // Escape
      if (event.key === 'Escape') {
        onClose?.();
      }
    };

    document.addEventListener('keydown', handleKeyDown);
    firstElement?.focus();

    return () => {
      document.removeEventListener('keydown', handleKeyDown);
    };
  }, [onClose]);

  return { modalRef };
};

export default useFocus;
```

## 사용방법
### confirm 모달

useConfirm 리턴값
- isConfirmVisible : confirm 모달의 visible 상태를 관리하는 boolean값
- confirmMessage : 모달의 컨텐츠로 들어갈 텍스트입니다. 모달 컴포넌트에 content 속성으로 전달합니다.
- showConfirm : isConfirmVisible을 ture로 바꿔주는 함수입니다. 인자로 모달의 컨텐츠로 들어갈 텍스트와 confirm 버튼을 누를 때 실행할 함수를 전달합니다.
- handleConfirm : confirm 버튼을 누를 때 실행할 함수입니다. 모달 컴포넌트에 onConfirm 속성으로 전달합니다.
- handleCancel : cancel 버튼을 누를 때 실행할 함수입니다. 모달 컴포넌트에 onCancel 속성으로 전달합니다.

```jsx
const Page = () => {

  // useConfirm 훅 사용
  const { isConfirmVisible, confirmMessage, showConfirm, handleConfirm, handleCancel } = useConfirm();

  const confirmAction = () => {
    showConfirm('게시글을 삭제할까요?', postDelete); // showConfirm의 인자로 모달의 컨텐츠로 들어갈 텍스트와 confirm 버튼을 누를 때 실행할 함수를 전달합니다.
  };

  const postDelete = () => {
    console.log('게시글 삭제!');
  }


  return (
    {isConfirmVisible && (
        <ConfirmModal
          content={confirmMessage}
          confirmText="확인"
          cancelText="취소"
          onConfirm={handleConfirm}
          onCancel={handleCancel}
        />
    )}
   /* ...생략... */
  )
}
```

### alert 모달

useAlert 리턴값
- isAlertVisible : alert 모달의 visible 상태를 관리하는 boolean값
- alertMessage : 모달의 컨텐츠로 들어갈 텍스트입니다. 모달 컴포넌트에 content 속성으로 전달합니다.
- showAlert : isAlertVisible을 ture로 바꿔주는 함수입니다. 인자로 모달의 컨텐츠로 들어갈 텍스트를 전달합니다.
- hideAlert : isAlertVisible을 false로 바꿔주는 함수입니다. 모달 컴포넌트에 onConfirm 속성으로 전달합니다.

```jsx
const Page = () => {

  // useAlert 훅 사용
  const { isAlertVisible, alertMessage, showAlert, hideAlert } = useAlert();

  const alertAction = () => {
    showAlert('게시글이 삭제되었습니다.'); // showAlert의 인자로 모달의 컨텐츠로 들어갈 텍스트를 전달합니다.
  };

  return (
    {isAlertVisible && (
        <AlertModal
          content={alertMessage}
          confirmText="확인"
          onConfirm={hideAlert}
        />
    )}
   /* ...생략... */
  )
}

```

## 기존 컴포넌트
📁 components/Modal.jsx
```jsx
import styled from 'styled-components';
import theme from '../style/theme';

// TODO : 키보드 접근성 구현
const Modal = ({ content, confirmText, cancelText, onConfirm, onCancel }) => {
  return (
    <ModalOverlay>
      <ModalContainer>
        <ModalContent>{content}</ModalContent>
        <ModalFooter>
          {cancelText && <Button onClick={onCancel}>{cancelText}</Button>}
          <Button single={!cancelText} onClick={onConfirm}>
            {confirmText}
          </Button>
        </ModalFooter>
      </ModalContainer>
    </ModalOverlay>
  );
};

export default Modal;

const ModalOverlay = styled.div`
  position: absolute;
  top: 0;
  left: 0;
  width: 410px;
  height: 100%;
  background: rgba(0, 0, 0, 0.4);
  display: flex;
  justify-content: center;
  align-items: center;
  margin: 0 auto;
  z-index: 1000;
`;

const ModalContainer = styled.div`
  background: #fff;
  width: 90%;
  max-width: 260px;
  border-radius: 10px;
  border: 0.5px solid #DBDBDB;
`;

const ModalContent = styled.div`
  padding: 22px;
  text-align: center;
  white-space: pre-wrap;
  word-wrap: break-word;
  line-height: 22px;
`;

const ModalFooter = styled.div`
  display: flex;
  justify-content: flex-end;
  border-top: 0.5px solid #dbdbdb;
`;

const Button = styled.button`
  flex: 1;
  padding: 14px 0;
  border: none;
  border-radius: 0 0 10px 10px;
  cursor: pointer;

  &:first-child {
    color: ${(props) => (props.single ? theme.color.primary : theme.color.black)};
  }

  &:last-child {
    color: ${theme.color.primary};
    border-left: 0.5px solid #dbdbdb;
    border-radius: 0 0 10px 0;
  }
`;
```
📁 hooks/useModal.js
```js
import { useState } from 'react';

const useModal = () => {
  const [isModalVisible, setIsModalVisible] = useState(false);
  const [modalContent, setModalContent] = useState('');
  const [modalAction, setModalAction] = useState(null);

  const showModal = (message, callback) => {
    setModalContent(message);
    setModalAction(() => callback);
    setIsModalVisible(true);
  };

  const handleModalConfirm = () => {
    if (modalAction) modalAction();
    setIsModalVisible(false);
  };

  const handleModalCancel = () => {
    setIsModalVisible(false);
  };

  return {
    isModalVisible,
    modalContent,
    showModal,
    handleModalConfirm,
    handleModalCancel,
  };
};

export default useModal;
```