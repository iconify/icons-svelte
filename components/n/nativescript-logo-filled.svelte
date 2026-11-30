<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cqw73sdsn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cqw73sdsn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:nativescript-logo-filled" {...props}></Icon>
