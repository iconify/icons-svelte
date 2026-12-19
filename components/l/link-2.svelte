<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ilu1-h-0t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ilu1-h-0t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:link-2" {...props}></Icon>
