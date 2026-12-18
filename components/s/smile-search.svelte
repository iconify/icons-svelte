<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/ae9hytb0m.css';
import '../../css/l/lzv0xjbga.css';
import '../../css/m/m_r0_ib6g.css';
import '../../css/j/jex3xfbev.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ae9hytb0m"/><circle class="lzv0xjbga"/><circle class="m_r0_ib6g"/><path class="jex3xfbev"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:smile-search" {...props}></Icon>
