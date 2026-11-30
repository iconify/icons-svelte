<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qs13i154w.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qs13i154w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:processing-foundation-logo-filled" {...props}></Icon>
