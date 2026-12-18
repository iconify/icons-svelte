<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vubp2wsmf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vubp2wsmf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:shield-check" {...props}></Icon>
