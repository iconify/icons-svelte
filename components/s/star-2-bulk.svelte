<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/g/gcyik7hxi.css';
import '../../css/w/wwnuuv3es.css';
import '../../css/a/a4gwbj0vf.css';
import '../../css/n/nizxmvr0l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="gcyik7hxi"/><path class="wwnuuv3es"/><path class="a4gwbj0vf"/><path class="nizxmvr0l"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:star-2-bulk" {...props}></Icon>
