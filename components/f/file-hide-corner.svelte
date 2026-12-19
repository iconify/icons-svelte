<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/l19ycmbjc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="l19ycmbjc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-hide-corner" {...props}></Icon>
