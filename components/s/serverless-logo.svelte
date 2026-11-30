<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wpaz_gsnu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wpaz_gsnu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:serverless-logo" {...props}></Icon>
