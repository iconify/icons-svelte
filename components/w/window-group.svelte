<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/adej2rjwk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="adej2rjwk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:window-group" {...props}></Icon>
