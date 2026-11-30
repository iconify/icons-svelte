<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uh7ad5vuw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uh7ad5vuw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:sqlite-logo-filled" {...props}></Icon>
