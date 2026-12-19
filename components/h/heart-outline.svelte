<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/icnswobyp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="icnswobyp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:heart-outline" {...props}></Icon>
