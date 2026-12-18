<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/adqxhqbvn.css';
import '../../css/l/ly7scms6x.css';
import '../../css/c/c2h68eb_p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="adqxhqbvn"/><path class="ly7scms6x"/><path class="c2h68eb_p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:checkbox-multiple" {...props}></Icon>
