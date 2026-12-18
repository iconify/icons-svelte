<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fwvtmg0ah.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fwvtmg0ah"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:shield" {...props}></Icon>
