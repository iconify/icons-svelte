<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vq6mwfryv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vq6mwfryv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:simple-analytics-logo" {...props}></Icon>
