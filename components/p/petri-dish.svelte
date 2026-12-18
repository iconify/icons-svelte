<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/y28cn38wb.css';
import '../../css/t/tj0ap-jwq.css';
import '../../css/j/jkz72-2rz.css';
import '../../css/g/gr_z42btx.css';
import '../../css/u/udrsrzb1k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="y28cn38wb"/><path class="tj0ap-jwq"/><circle class="jkz72-2rz"/><circle class="gr_z42btx"/><circle class="udrsrzb1k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:petri-dish" {...props}></Icon>
