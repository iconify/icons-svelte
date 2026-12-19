<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hh7yzbb0a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hh7yzbb0a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-up-down" {...props}></Icon>
