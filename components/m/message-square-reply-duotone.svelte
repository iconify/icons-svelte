<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/zistk-b0s.css';
import '../../css/q/qdztklbgj.css';
import '../../css/z/za0gmsbht.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="zistk-b0s"/><path class="zistk-b0s"/><path class="qdztklbgj"/><path class="za0gmsbht"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:message-square-reply-duotone" {...props}></Icon>
