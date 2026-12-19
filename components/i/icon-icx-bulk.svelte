<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/w/w5z5mjbqh.css';
import '../../css/a/a20j5qbnc.css';
import '../../css/a/ay3fovbvp.css';
import '../../css/h/hi7vs059r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="w5z5mjbqh"/><path class="a20j5qbnc"/><path class="ay3fovbvp"/><path class="hi7vs059r"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:icon-icx-bulk" {...props}></Icon>
