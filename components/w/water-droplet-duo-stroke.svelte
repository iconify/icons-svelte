<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kgu189bjt.css';
import '../../css/c/crebknhmu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kgu189bjt"/><path class="crebknhmu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:water-droplet-duo-stroke" {...props}></Icon>
