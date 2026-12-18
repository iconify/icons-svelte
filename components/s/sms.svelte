<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/h-ewlnbqg.css';
import '../../css/l/l2yo6hb1n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="h-ewlnbqg"/><line x1="7.25" x2="9.75" y1="18" y2="18"/><path class="l2yo6hb1n"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:sms" {...props}></Icon>
