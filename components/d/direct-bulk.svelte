<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/c/c1gmvpbxq.css';
import '../../css/f/fqfo3z1lb.css';
import '../../css/u/uzfcq4-um.css';
import '../../css/b/bvsqy9b4q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="c1gmvpbxq"/><path class="fqfo3z1lb"/><path class="uzfcq4-um"/><path class="bvsqy9b4q"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:direct-bulk" {...props}></Icon>
