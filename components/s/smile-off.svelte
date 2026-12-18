<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/h_akl_bco.css';
import '../../css/m/m_r0_ib6g.css';
import '../../css/n/nois3u-zo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="h_akl_bco"/><circle class="m_r0_ib6g"/><path class="nois3u-zo"/><line x1="3" x2="21" y1="3" y2="21"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:smile-off" {...props}></Icon>
