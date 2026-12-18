<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/z/z_mj4-7og.css';
import '../../css/d/ds_nbdcaf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="z_mj4-7og"/><rect class="ds_nbdcaf"/><line x1="9" x2="15" y1="5.75" y2="5.75"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:game-cartridge" {...props}></Icon>
