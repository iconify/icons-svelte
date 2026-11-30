<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bpsnvj2ju.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bpsnvj2ju"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:xstate-logo-filled" {...props}></Icon>
