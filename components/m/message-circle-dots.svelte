<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n7kw2c-si.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="n7kw2c-si"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-circle-dots" {...props}></Icon>
