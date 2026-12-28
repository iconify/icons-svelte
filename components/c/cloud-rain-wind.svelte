<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fvkh_ubjy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fvkh_ubjy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:cloud-rain-wind" {...props}></Icon>
