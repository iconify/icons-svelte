<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/sfp-pd4ag.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sfp-pd4ag"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:user-clock" {...props}></Icon>
