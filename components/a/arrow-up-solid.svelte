<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iq-nxga1i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iq-nxga1i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:arrow-up-solid" {...props}></Icon>
