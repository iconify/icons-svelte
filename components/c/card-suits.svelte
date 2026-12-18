<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/hxfo5v4iw.css';
import '../../css/n/nqfk5pjdz.css';
import '../../css/x/xfuncqbbl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hxfo5v4iw"/><path class="nqfk5pjdz"/><path class="xfuncqbbl"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:card-suits" {...props}></Icon>
