<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/a/ap2ilbblh.css';
import '../../css/j/jhcqyxb4k.css';
import '../../css/t/tsfws1acb.css';
import '../../css/t/tbdvsbxgc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ap2ilbblh"/><path class="jhcqyxb4k"/><path class="tsfws1acb"/><path class="tbdvsbxgc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:spotify-bulk" {...props}></Icon>
