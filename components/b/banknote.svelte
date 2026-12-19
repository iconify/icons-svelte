<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mmhopab7e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mmhopab7e"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:banknote" {...props}></Icon>
