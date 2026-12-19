<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hvt6qvbri.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hvt6qvbri"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chevron-line-right" {...props}></Icon>
