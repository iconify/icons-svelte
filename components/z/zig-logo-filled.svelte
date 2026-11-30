<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qx3alumpw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qx3alumpw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:zig-logo-filled" {...props}></Icon>
