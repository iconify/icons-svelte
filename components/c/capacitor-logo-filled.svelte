<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f8v9_6pct.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f8v9_6pct"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:capacitor-logo-filled" {...props}></Icon>
