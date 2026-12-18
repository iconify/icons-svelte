<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/d/ddbnb8bla.css';
import '../../css/y/yukx6eb0d.css';
import '../../css/z/zbhj79-av.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ddbnb8bla"/><circle class="yukx6eb0d"/><path class="zbhj79-av"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:location-pin-info" {...props}></Icon>
