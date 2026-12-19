<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/r/r4zu-pb_a.css';
import '../../css/v/v026g4akn.css';
import '../../css/q/qiyo2ub3k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="r4zu-pb_a"/><path class="v026g4akn"/><path class="qiyo2ub3k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:bucket-bold" {...props}></Icon>
