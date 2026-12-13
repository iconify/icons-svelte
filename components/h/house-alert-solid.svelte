<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mr42o1bsp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mr42o1bsp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:house-alert-solid" {...props}></Icon>
