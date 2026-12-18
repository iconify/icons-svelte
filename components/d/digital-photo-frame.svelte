<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/ysp5zk7hz.css';
import '../../css/x/xd29djnsj.css';
import '../../css/o/o8p92ubfv.css';
import '../../css/z/ziy_e6btg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="ysp5zk7hz"/><path class="xd29djnsj"/><circle class="o8p92ubfv"/><path class="ziy_e6btg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:digital-photo-frame" {...props}></Icon>
