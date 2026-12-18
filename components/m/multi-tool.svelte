<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/v/v2zrlt31d.css';
import '../../css/p/pycwafbxz.css';
import '../../css/v/vchjptkob.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="v2zrlt31d"/><circle class="pycwafbxz"/><path class="vchjptkob"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:multi-tool" {...props}></Icon>
