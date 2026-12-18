<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/r/rf4hs30dp.css';
import '../../css/m/m-b__ibxs.css';
import '../../css/p/ppqndob_j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rf4hs30dp"/><circle class="m-b__ibxs"/><circle class="ppqndob_j"/><line x1="13" x2="19" y1="11" y2="4"/><line x1="17.75" x2="20.25" y1="3" y2="5"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:lawn-mower" {...props}></Icon>
