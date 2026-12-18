<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/s/sory8rbxi.css';
import '../../css/g/g4osnobkt.css';
import '../../css/i/ilzch2bnz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="sory8rbxi"/><rect class="g4osnobkt"/><path class="ilzch2bnz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:person-lying" {...props}></Icon>
