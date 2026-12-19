<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h3pywvbsh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h3pywvbsh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:search-information" {...props}></Icon>
