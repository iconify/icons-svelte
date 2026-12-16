<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kx4bdm8do.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kx4bdm8do"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:reduce-motion-solid" {...props}></Icon>
