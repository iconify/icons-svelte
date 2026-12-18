<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/v/v-2iygbgq.css';
import '../../css/g/gcmpfpb3s.css';
import '../../css/v/v9ujpzbis.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="v-2iygbgq"/><circle class="gcmpfpb3s"/><path class="v9ujpzbis"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:parent-child" {...props}></Icon>
