<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/o2uci9bxe.css';
import '../../css/m/myl6tccpd.css';
import '../../css/o/oq_zxfbcx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="o2uci9bxe"/><path class="myl6tccpd"/><path class="oq_zxfbcx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:axe-filled" {...props}></Icon>
