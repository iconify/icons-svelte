<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hwy7p-gni.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hwy7p-gni"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:codefactor-logo-filled" {...props}></Icon>
