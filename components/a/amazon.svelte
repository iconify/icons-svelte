<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wd5r3abcx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wd5r3abcx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:amazon" {...props}></Icon>
