<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/j/jtzp7rbiy.css';
import '../../css/i/i1t46rt8z.css';
import '../../css/s/sgkgbql0n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="jtzp7rbiy"/><circle class="i1t46rt8z"/><circle class="sgkgbql0n"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:doorbell" {...props}></Icon>
