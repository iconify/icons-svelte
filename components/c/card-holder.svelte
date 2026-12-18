<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xlyf8bbbd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xlyf8bbbd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:card-holder" {...props}></Icon>
