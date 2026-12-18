<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/yq30cdbdz.css';
import '../../css/n/nrzdpybei.css';
import '../../css/v/vp7qfcbub.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="yq30cdbdz"/><circle class="nrzdpybei"/><path class="vp7qfcbub"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:conference-call" {...props}></Icon>
