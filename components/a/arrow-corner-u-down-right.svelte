<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cwu7jbbiq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cwu7jbbiq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-corner-u-down-right" {...props}></Icon>
