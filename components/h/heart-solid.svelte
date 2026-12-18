<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f_0896r2d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f_0896r2d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:heart-solid" {...props}></Icon>
