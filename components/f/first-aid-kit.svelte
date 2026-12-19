<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l8q-kuuyv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l8q-kuuyv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:first-aid-kit" {...props}></Icon>
