<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wc1cufobm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wc1cufobm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:phone" {...props}></Icon>
