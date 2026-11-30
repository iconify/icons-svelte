<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/yyfu13bkn.css';
import '../../css/g/g_4d_1o-q.css';
import '../../css/o/okp7pp4nk.css';
import '../../css/e/e68h271iz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="yyfu13bkn"/><path class="g_4d_1o-q"/><path class="okp7pp4nk"/><path class="e68h271iz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:star-plus-duotone" {...props}></Icon>
