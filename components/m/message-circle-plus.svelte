<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n6r44fb2d.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n6r44fb2d"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-circle-plus" {...props}></Icon>
