<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e06qwy-er.css';
import '../../css/p/pnt-a_blj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e06qwy-er"/><path class="pnt-a_blj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:wallet-duo-stroke" {...props}></Icon>
