<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/irelrp9yf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="irelrp9yf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:amp-logo-filled" {...props}></Icon>
