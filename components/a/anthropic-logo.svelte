<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hzrbdo5uk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hzrbdo5uk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:anthropic-logo" {...props}></Icon>
