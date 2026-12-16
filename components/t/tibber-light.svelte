<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kab_gpbcd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="kab_gpbcd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:tibber-light" {...props}></Icon>
