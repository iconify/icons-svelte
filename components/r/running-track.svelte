<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/l/lh0nnqfbh.css';
import '../../css/j/j1-anqbom.css';
import '../../css/d/dqqydsjrg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="lh0nnqfbh"/><rect class="j1-anqbom"/><rect class="dqqydsjrg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:running-track" {...props}></Icon>
