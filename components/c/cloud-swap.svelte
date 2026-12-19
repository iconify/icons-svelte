<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gx6wfth3h.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gx6wfth3h"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:cloud-swap" {...props}></Icon>
