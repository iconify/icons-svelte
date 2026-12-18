<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/x/xd7qjacxg.css';
import '../../css/v/vqmqlnbmt.css';
import '../../css/c/czdscmbfn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xd7qjacxg"/><circle class="vqmqlnbmt"/><path class="czdscmbfn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:horse" {...props}></Icon>
