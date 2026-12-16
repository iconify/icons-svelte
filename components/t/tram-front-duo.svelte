<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/z/zv0rk9bcn.css';
import '../../css/q/qcwauib5h.css';
import '../../css/m/mparuzbuq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="wm-k zv0rk9bcn"/><path class="qcwauib5h wm-k"/><path class="mparuzbuq wm-k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:tram-front-duo" {...props}></Icon>
