<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ivc4uho0e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ivc4uho0e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:hack-the-box-logo" {...props}></Icon>
