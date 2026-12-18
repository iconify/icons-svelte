<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mgeg2jbbg.css';
import '../../css/s/s-k_dnbnz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mgeg2jbbg"/><path class="s-k_dnbnz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:volume-two-duo-stroke" {...props}></Icon>
