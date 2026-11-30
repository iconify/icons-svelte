<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/c/criru6mbh.css';
import '../../css/k/k2m47zbvm.css';
import '../../css/e/e63hjvcul.css';
import '../../css/u/uswo3gbht.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="criru6mbh"/><path class="k2m47zbvm"/><path class="e63hjvcul"/><path class="uswo3gbht"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:playing-cards-fan-filled" {...props}></Icon>
