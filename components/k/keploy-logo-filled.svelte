<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x4lfnib9q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x4lfnib9q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:keploy-logo-filled" {...props}></Icon>
