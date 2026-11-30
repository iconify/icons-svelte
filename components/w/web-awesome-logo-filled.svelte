<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wfx9cjpcx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wfx9cjpcx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:web-awesome-logo-filled" {...props}></Icon>
