<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vh9szvamp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vh9szvamp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:python-logo" {...props}></Icon>
