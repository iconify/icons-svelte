<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/anvwuvbgn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="anvwuvbgn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:cloudbees-logo" {...props}></Icon>
