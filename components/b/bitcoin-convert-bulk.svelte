<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/z/zlkwvnbhu.css';
import '../../css/t/t7ncz5hqw.css';
import '../../css/i/iwctq0b4z.css';
import '../../css/e/e7eylobvt.css';
import '../../css/j/jj77ftbun.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path clip-rule="evenodd" class="zlkwvnbhu"/><path clip-rule="evenodd" class="t7ncz5hqw"/><path class="iwctq0b4z"/><path class="e7eylobvt"/><path class="jj77ftbun"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:bitcoin-convert-bulk" {...props}></Icon>
