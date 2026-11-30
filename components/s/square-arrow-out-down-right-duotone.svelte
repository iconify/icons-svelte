<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/ihz3ecgtt.css';
import '../../css/m/mqr7uytzb.css';
import '../../css/d/d9fk16mcc.css';
import '../../css/n/ne_b8wtyo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ihz3ecgtt"/><path class="mqr7uytzb"/><path class="d9fk16mcc"/><path class="ne_b8wtyo"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:square-arrow-out-down-right-duotone" {...props}></Icon>
