<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a2y11gb1t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a2y11gb1t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:codesandbox-logo-filled" {...props}></Icon>
