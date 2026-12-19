<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/pd7tl3bpf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="pd7tl3bpf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:droplet-health-plus" {...props}></Icon>
