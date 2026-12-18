<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/b/b45685p1d.css';
import '../../css/v/v-ism6bsv.css';
import '../../css/y/yhcdqpbuu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="b45685p1d"/><circle class="v-ism6bsv"/><line x1="12" x2="12" y1="13.25" y2="21"/><line x1="9" x2="15" y1="21" y2="21"/><circle class="yhcdqpbuu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:speed-camera" {...props}></Icon>
