<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/w/wrdcgcu4a.css';
import '../../css/n/np5-m8bdl.css';
import '../../css/k/km8emob2x.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="wrdcgcu4a"/><rect class="np5-m8bdl"/><circle class="km8emob2x"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:binder" {...props}></Icon>
