<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pnigqjbjl.css';
import '../../css/r/rwzfq29ln.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pnigqjbjl"/><path class="rwzfq29ln"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:map-pin-duo-stroke" {...props}></Icon>
