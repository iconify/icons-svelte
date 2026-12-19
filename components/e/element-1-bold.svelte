<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/f/fh4lmqtdw.css';
import '../../css/q/qtqmdyb1i.css';
import '../../css/p/pgw4pue5u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="fh4lmqtdw"/><path class="qtqmdyb1i"/><path class="pgw4pue5u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:element-1-bold" {...props}></Icon>
