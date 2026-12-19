<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lx29ygbok.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lx29ygbok"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:droplet-pulse" {...props}></Icon>
