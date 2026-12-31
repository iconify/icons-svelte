<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q2jtu759i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="q2jtu759i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="selfhst:zfs-rent" {...props}></Icon>
