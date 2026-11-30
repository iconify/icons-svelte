<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hc4ihsbjf.css';
import '../../css/x/xpsn_b74j.css';
import '../../css/u/u6tiscq0f.css';
import '../../css/z/zrrrkac1p.css';
import '../../css/n/ny1ap76hj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="hc4ihsbjf"/><path class="xpsn_b74j"/><path class="u6tiscq0f"/><path class="zrrrkac1p"/><path class="ny1ap76hj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:printer-filled" {...props}></Icon>
