<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/m/m4l-9ybuj.css';
import '../../css/l/lzv0xjbga.css';
import '../../css/m/m_r0_ib6g.css';
import '../../css/i/iihxh6b4n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="m4l-9ybuj"/><circle class="lzv0xjbga"/><circle class="m_r0_ib6g"/><path class="iihxh6b4n"/><line x1="7.97" x2="16.03" y1="15.5" y2="15.5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:grin" {...props}></Icon>
