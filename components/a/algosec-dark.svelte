<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iv1_l_a8p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="iv1_l_a8p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:algosec-dark" {...props}></Icon>
