<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/f/fqfo3z1lb.css';
import '../../css/a/ayebh7bqs.css';
import '../../css/h/huuy_6ini.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="fqfo3z1lb"/><path class="ayebh7bqs"/><path class="huuy_6ini"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:direct-send-bold" {...props}></Icon>
