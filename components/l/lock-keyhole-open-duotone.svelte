<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/lmmfbo2mt.css';
import '../../css/k/kzjenwi8x.css';
import '../../css/c/cbgw5tb5b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="lmmfbo2mt"/><path class="kzjenwi8x"/><path class="lmmfbo2mt"/><path class="cbgw5tb5b"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:lock-keyhole-open-duotone" {...props}></Icon>
