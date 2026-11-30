<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/m5gj17g8y.css';
import '../../css/y/yiu6d6b6b.css';
import '../../css/x/xehqfdynx.css';
import '../../css/q/qrq72_-8x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="m5gj17g8y"/><path class="yiu6d6b6b"/><path class="xehqfdynx"/><path class="qrq72_-8x"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:rotate-cw-duotone" {...props}></Icon>
