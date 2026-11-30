<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/q4qcbkh9e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q4qcbkh9e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:resend-logo" {...props}></Icon>
