<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/leud520lu.css';
import '../../css/k/kx3o2ybll.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="leud520lu"/><path class="kx3o2ybll"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:google-duo-stroke" {...props}></Icon>
