# React Native Interview Questions - Answers

## Question 1: How do you prevent unnecessary re-renders in a large FlatList?

### Simple Answer:
To prevent unnecessary re-renders in a large FlatList, I use these techniques:

1. **Use `keyExtractor` properly**
   - Give each item a unique, stable key
   - Example: `keyExtractor={(item) => item.id.toString()}`

2. **Implement `React.memo` on list items**
   - Wrap your item component with `React.memo` to prevent re-renders when props haven't changed
   ```javascript
   const ListItem = React.memo(({ item }) => {
     return <View><Text>{item.name}</Text></View>
   });
   ```

3. **Use `getItemLayout` (if items have fixed height)**
   - Helps FlatList skip measuring items, making scrolling smoother
   ```javascript
   getItemLayout={(data, index) => ({
     length: ITEM_HEIGHT,
     offset: ITEM_HEIGHT * index,
     index,
   })}
   ```

4. **Set `removeClippedSubviews={true}`**
   - Removes views that are off-screen from the native view hierarchy
   - Saves memory and improves performance

5. **Use `maxToRenderPerBatch` and `windowSize` props**
   - Control how many items render at once
   - Example: `maxToRenderPerBatch={10}` and `windowSize={5}`

6. **Avoid inline functions and objects**
   - Don't create new functions in the render method
   - Use `useCallback` for event handlers

### Practical Example:
```javascript
const MyList = () => {
  const renderItem = useCallback(({ item }) => (
    <ListItem item={item} />
  ), []);

  return (
    <FlatList
      data={data}
      renderItem={renderItem}
      keyExtractor={(item) => item.id}
      removeClippedSubviews={true}
      maxToRenderPerBatch={10}
      windowSize={5}
    />
  );
};
```

---

## Question 2: What is the "Bridge" in React Native? Why does it matter for app performance?

### Simple Answer:

**What is the Bridge?**
- The Bridge is like a **translator** between JavaScript code and native code (Swift/Kotlin)
- Your React Native app has two sides:
  - **JavaScript side**: Your React code runs here
  - **Native side**: iOS/Android native features run here
- The Bridge connects these two sides so they can talk to each other

### How it works:
1. When you write JavaScript code (like updating UI)
2. The message goes through the Bridge
3. Native code receives it and performs the action
4. Results come back through the Bridge to JavaScript

### Why it matters for performance:

**The Problem:**
- Every message passing through the Bridge takes time
- If you send too many messages, the Bridge gets congested (like traffic jam)
- This causes:
  - UI lag
  - Slow animations
  - Dropped frames (janky scrolling)

**Example of Bridge bottleneck:**
```javascript
// BAD - This sends many messages through the Bridge
onScroll={(event) => {
  // This runs on every scroll pixel - hundreds of messages!
  setScrollPosition(event.nativeEvent.contentOffset.y);
}}
```

**How to improve performance:**

1. **Use Native Driver for animations**
   - Animations run on native side without Bridge
   ```javascript
   Animated.timing(value, {
     toValue: 100,
     useNativeDriver: true, // ✅ Bypass the Bridge!
   }).start();
   ```

2. **Batch updates**
   - Group multiple updates together instead of one-by-one

3. **Use libraries like Reanimated**
   - Runs animations completely on native side
   - No Bridge communication during animation

4. **Minimize Bridge calls**
   - Don't update state on every scroll event
   - Use throttling or debouncing

### Real-world analogy:
Think of the Bridge like a tunnel between two cities:
- **Few cars** (messages) = fast travel ✅
- **Too many cars** = traffic jam = slow performance ❌

That's why modern React Native solutions (like New Architecture/Fabric) are replacing the Bridge with faster communication methods!

---

## Summary

**FlatList Performance**: Use memoization, proper keys, and optimize rendering settings to prevent unnecessary re-renders.

**Bridge**: It's the communication layer between JavaScript and Native code. Too much Bridge traffic = slow app, so we minimize it using native drivers and optimized code.

---

### GitHub Repository
This README demonstrates understanding of:
- React Native performance optimization
- Component lifecycle and rendering
- Native bridge architecture
- Best practices for mobile development

Created for Brixo Front End Developer Application
