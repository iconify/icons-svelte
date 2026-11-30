<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o83mb0bxl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o83mb0bxl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:deepmind-logo" {...props}></Icon>
