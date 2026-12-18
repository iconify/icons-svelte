<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sale9zhrr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sale9zhrr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:information-circle-solid" {...props}></Icon>
