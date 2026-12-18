<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hemjizbas.css';
import '../../css/q/qmw07otma.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hemjizbas"/><path class="qmw07otma"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:water-droplet-contrast" {...props}></Icon>
