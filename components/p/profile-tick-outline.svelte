<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/t/t981yebtv.css';
import '../../css/g/g7ej9abev.css';
import '../../css/j/jov0hobyy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="t981yebtv"/><path class="g7ej9abev"/><path class="jov0hobyy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:profile-tick-outline" {...props}></Icon>
