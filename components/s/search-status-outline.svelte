<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/h8b-kxbfw.css';
import '../../css/f/fid5xwjrj.css';
import '../../css/b/b1p2-5z1c.css';
import '../../css/q/qd1bvo_9m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="h8b-kxbfw"/><path class="fid5xwjrj"/><path class="b1p2-5z1c"/><path class="qd1bvo_9m"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:search-status-outline" {...props}></Icon>
