<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gbz239b7n.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gbz239b7n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:uikit-tooltip" {...props}></Icon>
