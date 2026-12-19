<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/a/ag448szuj.css';
import '../../css/y/yzbsfw6-n.css';
import '../../css/r/rik_3dbyz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ag448szuj"/><path class="yzbsfw6-n"/><path class="rik_3dbyz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:key-outline" {...props}></Icon>
