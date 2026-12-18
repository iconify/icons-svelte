<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/xk3a7cuol.css';
import '../../css/s/sw2cxf3ev.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xk3a7cuol"/><line x1="16.75" x2="18.25" y1="9.25" y2="7.75"/><path class="sw2cxf3ev"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:jerrycan" {...props}></Icon>
