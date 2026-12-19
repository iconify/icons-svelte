<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mf5oedbcs.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mf5oedbcs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:battery-lightning-2" {...props}></Icon>
