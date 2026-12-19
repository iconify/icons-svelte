<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oxh9haczp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oxh9haczp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:chainlink-link-twotone" {...props}></Icon>
