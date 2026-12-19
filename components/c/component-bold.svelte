<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/im-drpblh.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="im-drpblh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:component-bold" {...props}></Icon>
