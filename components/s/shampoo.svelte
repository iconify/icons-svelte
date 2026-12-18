<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/g/gx1pj4l5p.css';
import '../../css/d/dvzrrbx0z.css';
import '../../css/s/sqj-z4bqw.css';
import '../../css/v/vtafy-bzc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="gx1pj4l5p"/><path class="dvzrrbx0z"/><circle class="sqj-z4bqw"/><circle class="vtafy-bzc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:shampoo" {...props}></Icon>
