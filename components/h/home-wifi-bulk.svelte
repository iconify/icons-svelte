<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/t/txzaf1u5e.css';
import '../../css/l/lvzu5gxcn.css';
import '../../css/l/l2eqd7b0k.css';
import '../../css/i/ibbrs0bon.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="txzaf1u5e"/><path class="lvzu5gxcn"/><path class="l2eqd7b0k"/><path class="ibbrs0bon"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:home-wifi-bulk" {...props}></Icon>
