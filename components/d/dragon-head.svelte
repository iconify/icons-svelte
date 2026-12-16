<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/e/eh_j4l7mw.css';
import '../../css/k/kw7b0nbyj.css';
import '../../css/q/q4n91ccvj.css';
import '../../css/m/m71zi0bkf.css';
import '../../css/z/zpr9tqogp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="eh_j4l7mw"/><path class="kw7b0nbyj wm-a"/><path class="q4n91ccvj"/><path class="m71zi0bkf wm-a"/><path class="zpr9tqogp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:dragon-head" {...props}></Icon>
