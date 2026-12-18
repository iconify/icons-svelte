<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/e/ezhuknb0i.css';
import '../../css/c/ch02wabht.css';
import '../../css/w/w8oc5dxpx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ezhuknb0i"/><path class="ch02wabht"/><circle class="w8oc5dxpx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:zebra" {...props}></Icon>
