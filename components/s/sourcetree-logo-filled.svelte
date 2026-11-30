<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ijxnvwb9v.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ijxnvwb9v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:sourcetree-logo-filled" {...props}></Icon>
