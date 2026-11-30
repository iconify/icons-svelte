<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cwgk9371f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cwgk9371f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:scrimba-logo-filled" {...props}></Icon>
