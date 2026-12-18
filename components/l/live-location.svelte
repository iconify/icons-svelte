<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/a9pmnt3vq.css';
import '../../css/m/m7h7ptblz.css';
import '../../css/c/co3x7rbjb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="a9pmnt3vq"/><circle class="m7h7ptblz"/><path class="co3x7rbjb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:live-location" {...props}></Icon>
