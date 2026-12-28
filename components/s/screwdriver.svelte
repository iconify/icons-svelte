<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/ma4_x_ipl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ma4_x_ipl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:screwdriver" {...props}></Icon>
