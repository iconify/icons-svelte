<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/os802-9ws.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="os802-9ws"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:burp-suite-logo-filled" {...props}></Icon>
