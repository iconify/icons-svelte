<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lwd89-b9d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="lwd89-b9d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:alarm-snooze-thin" {...props}></Icon>
