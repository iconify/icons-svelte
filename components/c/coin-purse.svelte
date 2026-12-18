<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/y/y3qjm7fsv.css';
import '../../css/f/fhj3-bh8f.css';
import '../../css/x/xdxjbh2bi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="y3qjm7fsv"/><circle class="fhj3-bh8f"/><circle class="xdxjbh2bi"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:coin-purse" {...props}></Icon>
