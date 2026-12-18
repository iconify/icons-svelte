<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yek41ib1b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="yek41ib1b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:citrix-light" {...props}></Icon>
