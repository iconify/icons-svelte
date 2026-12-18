<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vqxp28b3z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vqxp28b3z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:mic-on" {...props}></Icon>
