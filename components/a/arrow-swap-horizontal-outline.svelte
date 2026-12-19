<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/i/i1cloq0vv.css';
import '../../css/v/v4jjyrp8e.css';
import '../../css/x/xndm9u0os.css';
import '../../css/q/qsc4-d6sj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="i1cloq0vv"/><path class="v4jjyrp8e"/><path class="xndm9u0os"/><path class="qsc4-d6sj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:arrow-swap-horizontal-outline" {...props}></Icon>
