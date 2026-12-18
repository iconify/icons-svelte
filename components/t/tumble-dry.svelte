<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/sod_fohcf.css';
import '../../css/m/m2femvbve.css';
import '../../css/k/k5cuun4bu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="sod_fohcf"/><circle class="m2femvbve"/><circle class="k5cuun4bu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:tumble-dry" {...props}></Icon>
