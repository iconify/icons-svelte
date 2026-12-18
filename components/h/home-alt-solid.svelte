<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vx3d2jbwv.css';
import '../../css/h/hld_5ccvz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vx3d2jbwv"/><path class="hld_5ccvz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:home-alt-solid" {...props}></Icon>
