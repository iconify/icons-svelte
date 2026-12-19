<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/ijt6uemcx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ijt6uemcx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:train" {...props}></Icon>
