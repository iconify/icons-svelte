<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ivgl-rb3r.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ivgl-rb3r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:freebsd-logo" {...props}></Icon>
