<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k4511obqo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k4511obqo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:search-circle" {...props}></Icon>
