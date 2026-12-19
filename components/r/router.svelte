<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/o37do4bui.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o37do4bui"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:router" {...props}></Icon>
