<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/h/haq1j0b5g.css';
import '../../css/c/cduyxcb0r.css';
import '../../css/b/b4opcoitq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="haq1j0b5g"/><path class="cduyxcb0r"/><path class="b4opcoitq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:repeate-one-outline" {...props}></Icon>
