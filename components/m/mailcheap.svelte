<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ipp724bti.css';
import '../../css/d/dhhb48b2c.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="ipp724bti"/><path class="dhhb48b2c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:mailcheap" {...props}></Icon>
