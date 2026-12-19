<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/k22hndbrp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k22hndbrp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:message-square-code" {...props}></Icon>
