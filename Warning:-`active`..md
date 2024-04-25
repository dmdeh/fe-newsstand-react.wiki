# active Warning 발생
```shell
Warning: Received `false` for a non-boolean attribute `active`.
If you want to write it to the DOM, pass a string instead: active="false" or active={value.toString()}.
If you used to conditionally omit it with active={condition && value}, pass active={condition ? value : undefined} instead.
```

```js
return (
  <CategoryBtn
    key={index}
    onClick={() => handleCategoryClick(category)}
    active={category === activeCategory}.   // -> $active={category === activeCategory ? "true" : "false"}로 변경
    >
    {category}
  </CategoryBtn>
  );
}

const CategoryBtn = styled.button`
  color: #5c5c5c;
  padding: 0px 15px;
  ${(props) => props.active &&              // -> props.active === "true"로 변경
    `
    color: white;
    background: #6f6fff;
    padding: 0px 100px;
  `}
`;
```

## styled-components Warning

```shell
styled-components: it looks like an unknown prop "active" is being sent through to the DOM, which will likely trigger a React console error.
If you would like automatic filtering of unknown props, you can opt-into that behavior via `<StyleSheetManager shouldForwardProp={...}>`
(connect an API like `@emotion/is-prop-valid`) or consider using transient props (`$` prefix for automatic filtering.)
```

```js
return (
  <CategoryBtn
    key={index}
    onClick={() => handleCategoryClick(category)}
    $active={category === activeCategory ? "true" : "false"}
    >
    {category}
  </CategoryBtn>
  );
}

const CategoryBtn = styled.button`
  color: #5c5c5c;
  padding: 0px 15px;
  ${(props) => props.$active === "true" &&
    `
    color: white;
    background: #6f6fff;
    padding: 0px 100px;
  `}
`;
``` 
active 앞에 $를 붙여주고 해결.

transient prop. '$'는 해당 props가 일시적으로 사용되는 것임을 나타낸다.

이를 붙여주면 styled-components에서는 사용이 되지만, styled-components가 자동으로 필터링하여 DOM 요소로 전달하지 않는다.
