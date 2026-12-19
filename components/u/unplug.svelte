<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bfw012bjy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bfw012bjy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:unplug" {...props}></Icon>
