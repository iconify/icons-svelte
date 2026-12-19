<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/saxxff1cr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="saxxff1cr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:sim-card" {...props}></Icon>
