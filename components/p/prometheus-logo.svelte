<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/fmkkddbok.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fmkkddbok"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:prometheus-logo" {...props}></Icon>
