<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/d/d0azltb1u.css';
import '../../css/w/wgehvfbfn.css';
import '../../css/v/v0wj94bqg.css';
import '../../css/c/ckgr_tzft.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="d0azltb1u"/><path class="wgehvfbfn"/><path class="v0wj94bqg"/><path class="ckgr_tzft"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:directbox-receive-bulk" {...props}></Icon>
