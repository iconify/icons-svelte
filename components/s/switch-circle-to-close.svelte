<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mc-61va2a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mc-61va2a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:switch-circle-to-close" {...props}></Icon>
