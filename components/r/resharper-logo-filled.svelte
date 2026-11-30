<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qz7bdhbkf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qz7bdhbkf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:resharper-logo-filled" {...props}></Icon>
