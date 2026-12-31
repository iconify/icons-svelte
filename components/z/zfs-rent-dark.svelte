<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/tmywank7t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="tmywank7t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:zfs-rent-dark" {...props}></Icon>
