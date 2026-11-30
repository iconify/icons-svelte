<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fm91-eb_p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fm91-eb_p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:avaloniaui-logo-filled" {...props}></Icon>
