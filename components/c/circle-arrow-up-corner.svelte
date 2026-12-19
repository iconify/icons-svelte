<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xzsm9mb7y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xzsm9mb7y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-arrow-up-corner" {...props}></Icon>
