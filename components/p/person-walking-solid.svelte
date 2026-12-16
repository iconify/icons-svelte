<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/v1w-jzbgu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v1w-jzbgu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:person-walking-solid" {...props}></Icon>
