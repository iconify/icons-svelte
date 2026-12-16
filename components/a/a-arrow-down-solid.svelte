<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/ywlmu6bhg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ywlmu6bhg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:a-arrow-down-solid" {...props}></Icon>
