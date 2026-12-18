<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/asuw9-t5i.css';
import '../../css/y/ytopibb5c.css';
import '../../css/s/snx9kubwx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="asuw9-t5i"/><circle class="ytopibb5c"/><path class="snx9kubwx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:id-badge-check" {...props}></Icon>
