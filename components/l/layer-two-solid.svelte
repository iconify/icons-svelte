<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kes5xqbrn.css';
import '../../css/r/red7x1_2u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kes5xqbrn"/><path class="red7x1_2u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:layer-two-solid" {...props}></Icon>
