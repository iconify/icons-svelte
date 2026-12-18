<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/n/npwo1wxid.css';
import '../../css/w/w87h3qw8j.css';
import '../../css/d/d0q4qccds.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="npwo1wxid"/><path class="w87h3qw8j"/><path class="d0q4qccds"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:upscale" {...props}></Icon>
