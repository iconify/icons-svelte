<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/hlf7colgb.css';
import '../../css/h/hf5203b0z.css';
import '../../css/l/lgbehmb8w.css';
import '../../css/j/jz_q51-av.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hlf7colgb"/><rect class="hf5203b0z"/><circle class="lgbehmb8w"/><path class="jz_q51-av"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:pagination" {...props}></Icon>
