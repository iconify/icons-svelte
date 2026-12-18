<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/adqxhqbvn.css';
import '../../css/l/ly7scms6x.css';
import '../../css/n/n9-ydcc9n.css';
import '../../css/n/nlv-eoo5z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="adqxhqbvn"/><path class="ly7scms6x"/><circle class="n9-ydcc9n"/><path class="nlv-eoo5z"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:music-library" {...props}></Icon>
