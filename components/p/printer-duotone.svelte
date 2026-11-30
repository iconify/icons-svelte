<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/afl16m7ed.css';
import '../../css/u/u6tiscq0f.css';
import '../../css/z/zrrrkac1p.css';
import '../../css/n/ny1ap76hj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="afl16m7ed"/><path class="u6tiscq0f"/><path class="zrrrkac1p"/><path class="ny1ap76hj"/><path class="u6tiscq0f"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:printer-duotone" {...props}></Icon>
